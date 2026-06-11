## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_rx.c`
- Purpose: main ath11k RX datapath implementation. It covers RX buffer/ring provisioning, REO/TID queue lifecycle, normal packet receive, RX error handling, HTT event parsing, fragment reassembly, and monitor/full-monitor processing.
- Important symbols/configuration: many `static inline` helpers abstract HAL RX descriptor parsing through `ab->hw_params.hw_ops`; `ATH11K_DP_RX_FRAGMENT_TIMEOUT_MS` drives fragment expiry; RX/TID lifecycle centers on `ath11k_peer_rx_tid_setup()`, `ath11k_peer_rx_tid_delete()`, `ath11k_dp_rx_frag_h_mpdu()`, and `ath11k_dp_rx_h_defrag_reo_reinject()`.
- Normal RX integration: `ath11k_dp_process_rx()` reaps REO destination rings, resolves `buf_id` via `idr`, unmaps DMA, builds per-radio MSDU queues, then `ath11k_dp_rx_process_msdu()` validates TLVs/lengths, coalesces multi-buffer MSDUs, decodes PPDU/MPDU metadata, and `ath11k_dp_rx_deliver_msdu()` hands packets to mac80211 via `ieee80211_rx_napi()`.
- Control/metadata integration: `ath11k_dp_htt_htc_t2h_msg_handler()` dispatches HTT target-to-host events such as peer map/unmap, PPDU stats, pktlog, extended stats, and backpressure. `ath11k_dp_htt_tlv_iter()` is the generic TLV walker used by PPDU stats parsing.
- Error/edge handling: separate paths exist for REO exception (`ath11k_dp_process_rx_err()`), WBM release errors (`ath11k_dp_rx_process_wbm_err()`), RXDMA error rings (`ath11k_dp_process_rxdma_err()`), null queue descriptor violations, TKIP MIC failures, and fragment defrag/reinjection.
- Monitor mode role: the file implements both legacy monitor status reaping and full monitor mode. Key flows are `ath11k_dp_rx_process_mon_status()`, `ath11k_dp_rx_mon_dest_process()`, and `ath11k_dp_full_mon_process_rx()`, with PPDU matching between status and destination rings.
- Dependencies: Linux networking primitives (`sk_buff`, NAPI, timers, DMA, IDR, spinlocks), mac80211/802.11 helpers, HAL SRNG/descriptor helpers, peer tables, WMI reorder queue setup, debugfs stats, and REO command submission from `dp_tx.c`.
- Risks: heavy lock/DMA lifetime complexity (`base_lock`, `data_lock`, per-ring `srng->lock`, `idr_lock`); many hardware-mode branches (`rxdma1_enable`, `full_monitor_mode`, `rx_mac_buf_ring`); fragment/defrag correctness depends on sequence control, PN monotonicity, timer cleanup, and link-desc recycling; error paths are easy to leak or double-return descriptors if modified carelessly.
- Study notes: useful entry points are `ath11k_dp_process_rx()` for standard RX, `ath11k_dp_process_rx_err()` for fragment/error routing, `ath11k_peer_rx_tid_setup()` for BA/REO setup, and `ath11k_dp_rx_process_mon_rings()` for monitor flow.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_rx.h`
- Purpose: public RX datapath interface and small RX-specific format definitions shared across ath11k datapath code.
- Important symbols/configuration: `DP_RX_MPDU_ERR_*` bitmask values encode decoded RX attention errors; `enum dp_rx_decap_type` names hardware decapsulation modes; `DP_MAX_NWIFI_HDR_LEN` bounds native WiFi header rebuild storage.
- Data structures: `ath11k_dp_amsdu_subframe_hdr` and `ath11k_dp_rfc1042_hdr` describe on-wire/subframe headers used during undecapsulation and A-MSDU handling in `dp_rx.c`.
- Integration role: exports lifecycle/setup APIs for REO/RX rings, TID setup/cleanup, HTT RX handlers, monitor processing, pktlog timer control, and RX buffer replenishment. `dp_tx.c` depends on the REO/TID prototypes indirectly through shared datapath flows.
- Dependencies: pulls in `core.h`, `rx_desc.h`, and `debug.h`; its API surface assumes the core datapath types (`ath11k`, `ath11k_base`, `dp_rxdma_ring`, `hal_pn_type`, `napi_struct`) exist there.
- Risks: this header exposes a broad surface area; changing decap enums, error bits, or function signatures can silently desynchronize `dp_rx.c`, HTT/WMI callers, and monitor/error paths.
- Study notes: use this file as the RX API map; most runtime behavior lives in `dp_rx.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_tx.c`
- Purpose: main TX datapath and HTT command/control implementation. It covers packet enqueue, completion handling, REO command submission, HTT ring setup, PPDU/ext-stats requests, and monitor RX filter configuration.
- Important symbols/configuration: `ath11k_dp_tx()` is the data transmit entry point; `ath11k_dp_tx_get_encap_type()` chooses RAW/native-WiFi/Ethernet encap; `ath11k_dp_tx_send_reo_cmd()` submits REO commands and tracks completions; `ath11k_dp_tx_htt_srng_setup()` programs firmware-visible SRNG metadata.
- TX data path: `ath11k_dp_tx()` selects a TCL ring, allocates a per-packet IDR entry, fills `hal_tx_info`, optionally rewrites native WiFi QoS headers, DMA-maps the skb, writes a TCL descriptor, and increments `num_tx_pending`. Ring retry logic is gated by `ab->hw_params.tcl_ring_retry`.
- Completion path: `ath11k_dp_tx_completion_handler()` drains WBM completion rings into a software FIFO, parses `hal_tx_status`, resolves the original skb by descriptor cookie, updates cached per-peer stats/rates, and reports status through mac80211. HTT/FW-originated completions are handled separately by `ath11k_dp_tx_process_htt_tx_complete()`.
- REO/control integration: RX code depends on `ath11k_dp_tx_send_reo_cmd()` for TID queue update/delete/cache flush workflows. This file also emits HTT version requests, PPDU stats requests, extended stats requests, RX filter setup, and full monitor mode config commands.
- Dependencies: HAL TX descriptor builders, HTC transport, peer lookup, mac80211 TX status APIs, core HW params, debugfs STA stats, and ring ID/type translation logic shared with RX monitor configuration.
- Risks: correctness hinges on consistent IDR/DMA cleanup across multiple failure branches; completion handling mixes FW and TQM sources; raw mode adds encryption/MIC special cases; ring selection retry can obscure backpressure issues if stats are not watched.
- Study notes: read `ath11k_dp_tx()` with `ath11k_dp_tx_completion_handler()` as a pair, then `ath11k_dp_tx_htt_srng_setup()` and `ath11k_dp_tx_htt_monitor_mode_ring_config()` for firmware-facing setup.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_tx.h`
- Purpose: public TX datapath header exposing transmit, completion, REO command, HTT control, and monitor setup APIs.
- Important symbols/configuration: `struct ath11k_dp_htt_wbm_tx_status` is the compact FW completion payload used by the HTT completion path; exported functions split into packet TX, REO command submission, HTT requests, and RX monitor/ring filter configuration.
- Integration role: `dp_rx.c` relies on `ath11k_dp_tx_send_reo_cmd()` for RX reorder queue and cache management; setup code elsewhere uses HTT configuration prototypes from here.
- Dependencies: includes `core.h` and `hal_tx.h`; callers need core datapath structs and HAL enum definitions.
- Risks: interface changes affect both TX and RX datapath because REO command submission is shared across them.
- Study notes: this header is small but useful for locating TX/control entry points quickly.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/fw.c`
- Purpose: firmware container loading/parsing for ath11k firmware API packaging.
- Important symbols/configuration: `ath11k_fw_request_firmware_api_n()` validates `ATH11K_FIRMWARE_MAGIC`, iterates firmware IEs, and records AMSS/M3 image pointers plus feature bits; `ath11k_fw_pre_init()` tries API2 (`firmware-2.bin`) first and falls back to API1 semantics by version flag only.
- Integration role: populates `ab->fw` fields used by later boot code, especially `fw`, `api_version`, `amss_data/amss_len`, `m3_data/m3_len`, and `fw_features`.
- Dependencies: firmware request/release helpers, core firmware wrapper `ath11k_core_firmware_request()`, debug logging, and `struct ath11k_fw_ie`/`ab->fw` layout from unseen core headers.
- Risks: parser trusts the IE framing once validated; unsupported/unknown IEs are only warned and skipped. `ath11k_fw_pre_init()` always returns `0`, so callers must inspect `ab->fw.api_version` rather than infer API2 success from return value.
- Study notes: the file is a simple container parser, not full firmware loading logic; focus on IE validation and pointer assignment semantics.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/fw.h`
- Purpose: firmware packaging constants and minimal firmware lifecycle API.
- Important symbols/configuration: `ATH11K_FW_API2_FILE`, `ATH11K_FIRMWARE_MAGIC`, `enum ath11k_fw_ie_type` (timestamp, features, AMSS, M3), and placeholder `enum ath11k_fw_features` with only `ATH11K_FW_FEATURE_COUNT`.
- Integration role: defines the wire/container contract consumed by `fw.c`.
- Dependencies: none beyond standard include guards; concrete storage lives in core structures.
- Risks: feature enum currently has no named bits, so expanding firmware feature support requires synchronized parser/users.
- Study notes: read together with `fw.c`; this header is the schema definition.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal.c`
- Purpose: HAL SRNG/ring management layer. It defines ring capabilities, allocates shared head/tail-pointer memory, programs hardware ring registers, exposes ring access helpers, manages shadow-register support, and provides CE/link-descriptor helpers.
- Important symbols/configuration: `hw_srng_config_template[]` is the core ring-type capability table; `ath11k_hal_srng_setup()` instantiates a ring; `ath11k_hal_srng_access_begin()/end()` implement cached pointer sync plus memory barriers; `ath11k_hal_srng_shadow_config()` registers non-CE shadowed rings.
- Ring mechanics: source and destination rings are handled differently, including separate pointer ownership for LMAC vs non-LMAC rings. Access helpers such as `ath11k_hal_srng_src_get_next_entry()`, `ath11k_hal_srng_dst_get_next_entry()`, and `*_num_free()` are the low-level primitives heavily used by both `dp_rx.c` and `dp_tx.c`.
- Hardware init role: `ath11k_hal_srng_src_hw_init()` and `_dst_hw_init()` write MMIO register blocks for base addresses, sizes, MSI parameters, interrupt thresholds, and head/tail pointers. `ath11k_hal_setup_link_idle_list()` programs WBM idle-link scatter lists.
- Dependencies: DMA coherent allocation, HIF MMIO accessors, HAL descriptor structs/macros from `hal_tx.h` and `hal_desc.h`, kernel lockdep registration, and ath11k hardware parameter tables.
- Risks: barrier and cached-pointer correctness are critical; bugs here can corrupt every datapath. LMAC vs host-owned ring differences and optional shadow-register mode add branching complexity. The static config table is effectively ABI for ring sizes/layouts seen by later setup code.
- Study notes: start with `hw_srng_config_template[]`, then `ath11k_hal_srng_setup()`, then the access-begin/end helpers. Most datapath code assumes these semantics rather than rechecking hardware directly.
