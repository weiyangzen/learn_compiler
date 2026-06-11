# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/wmi.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/ath/ath11k/wmi.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath11k/wmi.c/chunk-5fbbfc643db6-00001-of-00002_research.md` |
| 2 | 262144-286998 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath11k/wmi.c/chunk-5fbbfc643db6-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5fbbfc643db6-00001-of-00002`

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

### Chunk 2: `chunk-5fbbfc643db6-00002-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/wmi.c`

Partial view of ath11k WMI command construction and lifecycle glue. This chunk builds firmware TLV command buffers for debug logging, WMI attach/connect, WoWLAN, PNO, ARP/NS offload, GTK rekey offload, BIOS SAR/GEO tables, station keepalive, and 6 GHz regulatory capability checks.

Important symbols and flows:
- `ath11k_wmi_connect()`, `ath11k_wmi_attach()`, `ath11k_wmi_detach()`, `ath11k_wmi_pdev_attach()` manage WMI endpoint/pdev setup around `ab->wmi_ab`, `ab->htc.wmi_ep_count`, and hardware params.
- Most command functions allocate an skb with `ath11k_wmi_alloc_skb()`, fill a command struct TLV header using `FIELD_PREP(WMI_TLV_TAG, ...) | FIELD_PREP(WMI_TLV_LEN, ...)`, then submit via `ath11k_wmi_cmd_send()`.
- WoWLAN-related commands include `ath11k_wmi_wow_enable()`, `ath11k_wmi_wow_host_wakeup_ind()`, `ath11k_wmi_wow_add_wakeup_event()`, `ath11k_wmi_wow_add_pattern()`, `ath11k_wmi_wow_del_pattern()`, `ath11k_wmi_wow_config_pno()`.
- PNO start/stop generation is split into `ath11k_wmi_op_gen_config_pno_start()` and `_stop()`, then sent as `WMI_NETWORK_LIST_OFFLOAD_CONFIG_CMDID`.
- ARP/NS offload uses helpers `ath11k_wmi_fill_ns_offload()` and `ath11k_wmi_fill_arp_offload()` to append fixed and extended tuple arrays before `WMI_SET_ARP_NS_OFFLOAD_CMDID`.
- GTK offload commands use `GTK_OFFLOAD_ENABLE_OPCODE`, `GTK_OFFLOAD_DISABLE_OPCODE`, and `GTK_OFFLOAD_REQUEST_STATUS_OPCODE`.
- SAR/GEO table commands are BIOS-facing regulatory/power commands: `ath11k_wmi_pdev_set_bios_sar_table_param()` and `ath11k_wmi_pdev_set_bios_geo_table_param()`.
- `ath11k_wmi_supports_6ghz_cc_ext()` gates support on both `WMI_TLV_SERVICE_REG_CC_EXT_EVENT_SUPPORT` and `ar->supports_6ghz`.

Dependencies visible in this chunk:
- Linux networking/kernel primitives: `struct sk_buff`, `dev_kfree_skb()`, `memcpy()`, `memset()`, `roundup()`, `WARN_ON()`, `test_bit()`, `ether_addr_copy()`, `cpu_to_le64()`.
- ath11k local objects: `struct ath11k`, `struct ath11k_base`, `struct ath11k_vif`, `struct ath11k_pdev_wmi`, WMI command structs, hardware params, debug helpers.
- Firmware ABI constants: WMI command IDs, TLV tags, max tuple counts, WoW/PNO/GTK/SAR constants.
- Endianness/firmware transport handling via `ath11k_ce_byte_swap()` on byte arrays embedded in WMI payloads.

Integration role:
- This is firmware ABI marshalling code. It translates driver/mac80211 state into WMI TLV buffers consumed by ath11k firmware.
- The functions are likely called from suspend/resume, WoWLAN setup, scan offload, regulatory/SAR setup, vif offload configuration, and station keepalive paths.
- Correct length calculation and TLV ordering are critical because firmware parses these buffers directly.

Risks and sharp edges:
- Many functions do manual pointer arithmetic over skb data; malformed `len`, array counts, or TLV lengths can corrupt command layout.
- `ath11k_wmi_wow_add_pattern()` copies `pattern_len` into fixed buffers shown only as struct fields; visible code does not validate bounds.
- PNO start uses `pno->a_networks[0].channel_count` and channels, so callers must ensure at least one network exists.
- `ath11k_wmi_fill_ns_offload()` extended tuple count assumes `offload->ipv6_count > WMI_MAX_NS_OFFLOADS` when `ext` is true.
- Error ownership varies: some callers free skb on send failure, while most return `ath11k_wmi_cmd_send()` directly, implying send routine likely owns/free-handles skb behavior outside this chunk.
- `cmd->event_bitmap = (1 << event)` risks undefined or truncated behavior if `event` exceeds the bitmap width; no validation is visible here.

Study notes:
- Pay close attention to TLV header construction: every command uses `sizeof(struct) - TLV_HDR_SIZE` for the payload length.
- The byte-swap calls mark fields passed to firmware as transport-sensitive binary ABI, especially MACs, SSIDs, IPv6 addresses, GTK material, and pattern buffers.
- This chunk is useful for understanding how ath11k encodes WoWLAN and offload state into firmware commands, but caller-side validation and struct definitions are outside the visible prompt.
