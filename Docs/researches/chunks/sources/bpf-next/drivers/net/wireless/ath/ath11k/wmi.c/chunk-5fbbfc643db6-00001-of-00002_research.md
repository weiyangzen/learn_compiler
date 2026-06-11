## `sources/bpf-next/drivers/net/wireless/ath/ath11k/wmi.c`

**Purpose:** Implements much of ath11k’s WMI TLV command/event transport layer: building firmware command SKBs, parsing firmware TLV events, translating firmware capabilities/statistics/regulatory data into driver/mac80211 state, and dispatching WMI events to ath11k subsystems.

**Important symbols/configuration:**
- `wmi_tlv_policies[]`: per-tag minimum length validation for selected TLV tags.
- `ath11k_wmi_tlv_iter()`, `ath11k_wmi_tlv_parse_alloc()`: central TLV parsing helpers with bounds/min-length checks.
- `ath11k_wmi_cmd_send()` / `_nowait()`: prepends `wmi_cmd_hdr`, traces, sends via HTC, and waits on either WMI credits or CE descriptors depending on `hw_params.credit_flow`.
- Command builders cover vdev lifecycle, peers, scan, regulatory/country, beacon/probe/FILS templates, TWT, OBSS/BSS color, pktlog, spectral, DMA ring, LRO, thermal, 11d, CFR, and debug/unit-test commands.
- Service-ready handling parses service bitmaps, hardware modes, MAC/PHY caps, regulatory caps, DMA ring caps, and completes `service_ready`.
- Event dispatcher `ath11k_wmi_tlv_op_rx()` maps WMI event IDs to handlers and owns/freeing SKBs, except management RX where ownership transfers to mac80211 path.

**Dependencies:**
- Kernel networking/mac80211/cfg80211 APIs: `struct sk_buff`, `ieee80211_*`, `cfg80211` band/channel/survey constructs.
- ath11k internals: `core.h`, `debug.h`, `mac.h`, `hw.h`, `peer.h`, `testmode.h`, `p2p.h`.
- HTC transport via `ath11k_htc_send()`, `ath11k_htc_connect_service()`.
- Firmware ABI structs/enums/macros from WMI headers: `WMI_TAG_*`, `WMI_*_CMDID`, `FIELD_PREP/GET`, TLV headers, capability structs.
- Subsystems called from events: regulatory (`ath11k_reg_*`), debugfs stats, thermal, direct buffer ring, P2P NoA, CFR, testmode.

**Integration role:**
- Acts as the main firmware control-plane bridge. Upper ath11k/mac80211 operations call `ath11k_wmi_*` helpers to encode firmware commands. Firmware events arrive through HTC, are TLV-parsed here, then update driver state, complete waiters, queue work, or notify mac80211.
- Initialization path: service-ready events populate target caps/service map, `ath11k_wmi_cmd_init()` sends resource config, ready event completes unified readiness.
- Runtime paths include scan state transitions, management TX/RX completion, peer/vdev completions, regulatory updates, survey/statistics collection, beacon offload status, radar/DFS, thermal, WOW wakeup, GTK offload, and P2P/TWT/OBSS feature signaling.

**Risks / sharp edges visible in this chunk:**
- TLV parsing depends heavily on firmware ordering for repeated `WMI_TAG_ARRAY_STRUCT` sections, especially service-ready-ext parsing.
- Many command builders trust caller-provided counts and lengths after basic allocation math; overflow or ABI mismatch would be serious in kernel context.
- Several parsed pointers point into `skb->data`; handlers must not retain them beyond SKB lifetime unless copied.
- Some event pull helpers return pointers into temporary parse tables or SKB-backed structures; lifetime discipline is important.
- Regulatory parsing allocates multiple rule arrays and has several early-return paths; callers rely on cleanup via `ath11k_reg_reset_info()`.
- `ath11k_wmi_send_scan_start_cmd()` appears to copy hint BSSID in the direction `params -> hint_bssid` incorrectly shaped: `ether_addr_copy(&params->hint_bssid[i].bssid.addr[0], &hint_bssid->bssid.addr[0]);` writes into params from the uninitialized TLV destination, which is worth checking against the full file/history.
- `ath11k_wmi_vdev_install_key()` copies `key_len_aligned` bytes from `arg->key_data`; if caller only provides `key_len` valid bytes, padding read risk depends on caller allocation.
- This is partial: chunk ends inside `ath11k_wmi_fw_dbglog_cfg()`, so later command completion, remaining helpers, and file-level registration code are not visible.

**Study notes:**
- Start with `ath11k_wmi_tlv_op_rx()` to understand event flow, then trace individual handlers back to their `ath11k_pull_*` parsers.
- For command encoding patterns, compare simple fixed commands like `ath11k_wmi_vdev_delete()` with variable-length TLV commands like scan start, beacon template, peer assoc, and init.
- Pay attention to WMI ABI layout: every struct payload usually starts with `tlv_header`, and variable arrays are represented by a TLV header followed by packed fixed structs or bytes.
- Synchronization is mixed: completions for firmware command responses, RCU for vdev/ar/peer lookup, spinlocks for `data_lock`, `base_lock`, and TX management IDR.
- Firmware capability parsing is foundational: service bitmaps gate features, and service-ready-ext data fills `ab->pdevs`, `hal_reg_cap`, target pdev IDs, preferred hardware mode, and direct-buffer capabilities.
