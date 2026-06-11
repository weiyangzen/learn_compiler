## `sources/bpf-next/drivers/net/wireless/ath/ath10k/debugfs_sta.c`

Purpose: per-station debugfs support and station-scoped statistics accumulation for ath10k. It updates RX/TID and RX-duration counters from HTT/FW events, exposes manual aggregation controls (`addba`/`delba`), peer debug triggering, power-save state, TID stats dumps, and optional per-peer TX stats.

Important symbols/configuration:
- `ath10k_sta_update_rx_tid_stats_ampdu()` and `ath10k_sta_update_rx_tid_stats()` bucket RX aggregation/error counters into `struct ath10k_sta_tid_stats`.
- `ath10k_sta_update_rx_duration()` switches between legacy and extended firmware stats lists via `stats->extended`.
- Debugfs handlers: `fops_aggr_mode`, `fops_addba`, `fops_addba_resp`, `fops_delba`, `fops_peer_debug_trigger`, `fops_tid_stats_dump`, `fops_tx_stats`, `fops_peer_ps_state`.
- `PRINT_TID_STATS` formats masked TID counters using `ar->sta_tid_stats_mask`.
- `ath10k_sta_add_debugfs()` conditionally creates `tx_stats` only when peer stats and extended TX stats are enabled.

Dependencies:
- mac80211 station lookup and frame parsing: `ieee80211_find_sta_by_ifaddr()`, `ieee80211_is_data*()`, QoS TID extraction.
- WMI control path: `ath10k_wmi_addba_send()`, `ath10k_wmi_addba_set_resp()`, `ath10k_wmi_addba_clear_resp()`, `ath10k_wmi_delba_send()`, `ath10k_wmi_peer_set_param()`.
- Driver locking/state: `ar->conf_mutex`, `ar->data_lock`, RCU, `ATH10K_STATE_ON`.

Integration role:
- Bridges HTT RX indications / FW peer stats into user-readable debugfs views.
- Gives operators a manual override for aggregation negotiation on a single station, useful for interop/debug.
- Surfaces station TX-rate histogram data already collected elsewhere (`arsta->tx_stats`).

Risks:
- `ath10k_dbg_sta_read_peer_debug_trigger()` uses `char buf[8]` but formats a much longer help string; `scnprintf()` truncates safely, but the visible text will be incomplete.
- `ath10k_sta_update_extd_stats_rx_duration()` and legacy variant update `arsta->rx_duration` under RCU but without `data_lock`; correctness depends on wider concurrency assumptions not shown here.
- TID mask checks use `tid > IEEE80211_NUM_TIDS` in one path and loop `<= IEEE80211_NUM_TIDS`; this suggests the mask may intentionally include the non-QoS bucket, but it is easy to misread.

Study notes:
- Read this together with `struct ath10k_sta`, `struct ath10k_sta_tid_stats`, and firmware stats definitions to understand counter ownership.
- The debugfs ABI here is plain text and ad hoc; scripts consuming it must tolerate formatting changes and conditional file presence.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/hif.h`

Purpose: host interface abstraction layer for bus-specific transport implementations. It defines the HIF vtable and thin inline wrappers used by upper layers such as HTC, BMI, debug, and calibration paths.

Important symbols/configuration:
- `struct ath10k_hif_ops` is the core contract: DMA scatter-gather TX, diagnostic memory access, BMI exchange, start/stop, pipe mapping, MMIO access, power management, calibration fetch, and target info/log-mode hooks.
- `struct ath10k_hif_sg_item` is the transport-facing SG descriptor carrying DMA address, CPU VA, length, transfer id, and completion context.
- `enum ath_dbg_mode` names firmware logging transport modes.

Dependencies:
- Pulls in `core.h`, `bmi.h`, and `debug.h`; exposed methods use `struct ath10k`, `enum ath10k_firmware_mode`, and `struct bmi_target_info`.
- Inline wrappers assume `ar->hif.ops` is initialized by the bus backend.

Integration role:
- Decouples HTC/HTT/core logic from PCI/SDIO/etc. details.
- Encodes optional capabilities with NULL function pointers plus wrapper fallbacks such as `-EOPNOTSUPP` for `diag_write`, suspend/resume, EEPROM fetch, target info, and log mode.

Risks:
- Some wrappers call through unconditionally (`tx_sg`, `diag_read`, `exchange_bmi_msg`, `start`, `stop`, `map_service_to_pipe`, `get_free_queue_number`, `power_up`, `power_down`); missing ops would crash.
- `ath10k_hif_read32()` returns sentinel `0xdeaddead` on unsupported access, which can mask failures if callers do not validate it.
- This file is ABI-critical inside the driver: changes to function pointer semantics affect every bus backend.

Study notes:
- Treat this as the boundary between generic ath10k logic and transport drivers.
- The split between mandatory and optional ops is visible only by wrapper behavior, not by type annotations.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htc.c`

Purpose: implementation of HTC, the host-target control protocol layered over HIF. It handles endpoint setup, credit-based TX flow control, control message handshake, optional TX bundling for HL devices, RX trailer parsing, and endpoint callback dispatch.

Important symbols/configuration:
- TX path: `ath10k_htc_send()`, `ath10k_htc_prepare_tx_skb()`, `ath10k_htc_consume_credit()`, `ath10k_htc_release_credit()`, `ath10k_htc_notify_tx_completion()`.
- RX path: `ath10k_htc_rx_completion_handler()`, `ath10k_htc_process_trailer()`, `ath10k_htc_process_credit_report()`, lookahead helpers.
- Control/init: `ath10k_htc_wait_target()`, `ath10k_htc_connect_service()`, `ath10k_htc_start()`, `ath10k_htc_init()`.
- HL-specific bundling: `ath10k_htc_send_bundle_skbs()`, `ath10k_htc_send_bundle()`, `ath10k_htc_bundle_tx_work()`, `ath10k_htc_tx_complete_work()`.
- PKTLOG service hookup: `ath10k_htc_pktlog_connect()`.

Dependencies:
- Uses HIF transport via `ath10k_hif_tx_sg()`, `ath10k_hif_map_service_to_pipe()`, `ath10k_hif_send_complete_check()`.
- Uses Linux DMA/SKB/workqueue/completion/spinlock primitives extensively.
- Relies on protocol layouts from `htc.h` and device policy in `ar->hw_params` / `ar->bus_param`.

Integration role:
- Sits between the bus-specific HIF and higher WMI/HTT services.
- Establishes endpoint-to-service mapping and per-endpoint callbacks used later by HTT and control paths.
- Converts raw HIF completions into endpoint-specific completion handlers.

Risks:
- `ath10k_htc_build_tx_ctrl_skb()` reserves a hard-coded 20 bytes with a `FIXME`; alignment or headroom assumptions are historical and fragile.
- TX completion includes a hardware workaround: delayed unmap on a specific pipe to avoid SMMU faults. This is timing-sensitive and hardware-specific.
- Trailer parsing is defensive but permissive on unknown record ids; forward compatibility is good, but malformed record length handling is critical.
- Credit callbacks are invoked outside/inside `tx_lock` transitions; any callback assumptions about lock state must match this pattern.

Study notes:
- The pseudo-control endpoint (`ATH10K_HTC_SVC_ID_RSVD_CTRL`) is a special host-side shortcut and not a normal firmware service.
- Flow control is deliberately enabled only for WMI control unless overridden; most services disable it in connect flags.
- HL bundling is a separate execution mode, not a general fast path.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htc.h`

Purpose: protocol and host-side definitions for HTC. It declares on-wire headers/messages/trailers, service and endpoint identifiers, endpoint/HTC state structures, and the public HTC API used by the rest of the driver.

Important symbols/configuration:
- On-wire protocol: `struct ath10k_htc_hdr`, `struct ath10k_htc_msg`, `struct ath10k_htc_record`, record/message enums, and connection/status flags.
- Endpoint/service taxonomy: `enum ath10k_htc_svc_id`, `enum ath10k_htc_ep_id`.
- Host-side state: `struct ath10k_htc_ep`, `struct ath10k_htc`, callback tables `struct ath10k_htc_ops` / `struct ath10k_htc_ep_ops`.
- Bundling knobs: `HTC_HOST_MAX_MSG_PER_RX_BUNDLE`, `ATH10K_MAX_MSG_PER_HTC_TX_BUNDLE`, `ATH10K_MIN_CREDIT_PER_HTC_TX_BUNDLE`.
- `ath10k_htc_get_bundle_count()` extracts bundle count from header flags, including extra bits when `max_msgs > 16`.

Dependencies:
- Uses Linux packed/aligned/SKB/completion/bitfield infrastructure.
- Forward-declares `struct ath10k`; implementation in `htc.c` fills behavior.

Integration role:
- Defines the ABI between host ath10k code and firmware HTC messages.
- Provides the shape of callback-driven service connections that HTT and control logic bind to.

Risks:
- This header is protocol-sensitive: packed layout, alignment, and bit definitions must match firmware exactly.
- Naming has some duplicated prefixes (`ath10k_ath10k_htc_*`) that make the API harder to read but do not change semantics.
- Default assumptions about 4-byte alignment and fixed max lengths are embedded in macros and structs.

Study notes:
- Distinguish endpoint ids (transport channels) from service ids (logical protocols).
- `ATH10K_HTC_EP_0` is the control endpoint; data services are dynamically assigned other endpoints during connection.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt.c`

Purpose: partial HTT implementation covering firmware-version-specific message type normalization, RX descriptor ops instances for multiple chip families, HTC connection/bootstrap, and basic HTT setup sequencing.

Important symbols/configuration:
- T2H message remap tables: `htt_main_t2h_msg_types`, `htt_10x_t2h_msg_types`, `htt_tlv_t2h_msg_types`, `htt_10_4_t2h_msg_types`. These normalize firmware-specific numeric message ids into internal `enum htt_t2h_msg_type`.
- RX descriptor ops instances:
  - `qca988x_rx_desc_ops`: basic v1 layout.
  - `qca99x0_rx_desc_ops`: v1 layout plus L3 pad and MSDU-limit-error readers.
  - `wcn3990_rx_desc_ops`: v2 layout with explicit offset/getter functions.
- Connection/init/setup: `ath10k_htt_connect()`, `ath10k_htt_init()`, `ath10k_htt_setup()`, `ath10k_htt_verify_version()`.

Dependencies:
- HTC service connection through `ath10k_htc_connect_service()` and credit-flow/bundling helpers.
- Firmware capability selection through `ar->running_fw->fw_file.htt_op_version`.
- TX/RX backend selection via `ath10k_htt_set_tx_ops()` and `ath10k_htt_set_rx_ops()`.
- HTT control messages sent by helpers declared elsewhere: version request, frag-desc bank config, RX ring config, aggregation config.

Integration role:
- Binds HTT onto the HTC data service and selects wire-protocol interpretation based on firmware generation.
- Supplies hardware-specific RX descriptor accessors used later in RX processing.
- Performs early HTT handshake before TX/RX become fully operational.

Risks:
- Message remap arrays must stay aligned with firmware numeric enums; an index mismatch would silently decode wrong message types.
- `ath10k_htt_verify_version()` accepts only major versions 2 and 3, making compatibility explicitly narrow.
- `ath10k_htt_connect()` toggles credit flow based on `ath10k_hif_get_htt_tx_complete()` semantics; the naming suggests subtle behavior and is worth tracing.

Study notes:
- This file is mostly dispatch/bootstrap glue; the heavy HTT TX/RX logic lives in other translation units.
- The RX descriptor abstraction is central: v1/v2 layouts are hidden behind ops so later code can stay mostly generic.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt.h`

Purpose: HTT protocol and host-side definitions. It describes host-to-target and target-to-host message formats, RX/TX descriptor structures, ring setup/config messages, peer/security/event payloads, TX-fetch and queue-state machinery, RX descriptor abstraction, and the main `struct ath10k_htt` runtime state.

Important symbols/configuration:
- Protocol enums: `enum htt_h2t_msg_type`, firmware-specific T2H enums, normalized `enum htt_t2h_msg_type`.
- TX descriptors and flags: `struct htt_data_tx_desc`, `_64`, checksum/TID/peer flags, `HTT_DATA_TX_EXT_TID_*`.
- RX ring configuration: `struct htt_rx_ring_setup_*`, `enum htt_rx_ring_flags`, ring size/fill constants.
- Aggregation defaults: `ATH10K_HTT_MAX_NUM_AMSDU_DEFAULT`, `ATH10K_HTT_MAX_NUM_AMPDU_DEFAULT`.
- RX indication and peer/control events: `struct htt_rx_indication`, `htt_rx_flush`, `htt_rx_peer_map`, `htt_security_indication`, `htt_rx_addba`/`delba`, `htt_data_tx_completion`, `htt_mgmt_tx_completion`, `htt_tx_fetch_*`, `htt_tx_mode_switch_*`, `htt_peer_tx_stats`.
- Host runtime: `struct ath10k_htt` contains RX ring DMA state, pending TX accounting, txdone FIFO, completion queues, DMA-backed fragment/tx buffers, optional host queue-state sharing, and ops tables.
- RX descriptor abstraction: `struct ath10k_htt_rx_desc_ops` plus inline accessors and concrete descriptor layouts `htt_rx_desc_v1` / `v2`.

Dependencies:
- Includes mac80211, DMA, hashtable, kfifo, and ath10k-local headers `htc.h`, `hw.h`, `rx_desc.h`.
- Many packed structs are firmware ABI definitions; helpers depend on little-endian conversion macros.

Integration role:
- This is the authoritative HTT contract shared across TX, RX, rate control, reorder, offload, and debugging code.
- It centralizes both on-wire structures and the host bookkeeping needed to manage DMA rings and outstanding MSDUs.

Risks:
- Packed binary layout is extensive and hardware/firmware sensitive; even small field changes would break device communication.
- Several helpers default to v1 RX descriptor interpretation when ops are absent; new hardware support must override enough getters to avoid silent misreads.
- Queue-state, fetch, and in-order RX features are optional and version-specific, so feature gating must remain consistent with firmware capabilities.
- The code assumes `RX_HTT_HDR_STATUS_LEN == 64` across all descriptor layouts; this is a strong cross-file invariant.

Study notes:
- Read `struct ath10k_htt` in two halves: protocol-facing state (`eid`, versions, ops) and DMA/ring machinery (`rx_ring`, `frag_desc`, `txbuf`, pending TX).
- The inline wrappers clearly show which TX/RX ops are optional and which subsystems are pluggable per hardware/firmware combination.
