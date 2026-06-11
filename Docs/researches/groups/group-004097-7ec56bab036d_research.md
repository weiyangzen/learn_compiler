## `sources/bpf-next/net/mac80211/tx.c`

- Purpose: central mac80211 transmit-path implementation. It covers 802.11 header construction from 802.3 frames, key selection and software encryption, rate-control hookup, sequence numbering, fragmentation, power-save buffering, txq/fq/codel scheduling, fast-xmit and A-MSDU aggregation shortcuts, injected radiotap handling, pending-queue replay, and AP/IBSS/mesh beacon/probe/nullfunc/PS-Poll template generation.
- Important symbols/configuration:
  - TX pipeline: `ieee80211_tx_prepare()`, `invoke_tx_handlers_early()`, `invoke_tx_handlers_late()`, `ieee80211_tx()`, `__ieee80211_tx()`, `ieee80211_tx_dequeue()`.
  - Early handlers gate association/power-save/encryption state: `ieee80211_tx_h_dynamic_ps`, `ieee80211_tx_h_check_assoc`, `ieee80211_tx_h_ps_buf`, `ieee80211_tx_h_check_control_port_protocol`, `ieee80211_tx_h_select_key`.
  - Late handlers do mutable packet work: `ieee80211_tx_h_rate_ctrl`, `ieee80211_tx_h_sequence`, `ieee80211_tx_h_fragment`, `ieee80211_tx_h_stats`, `ieee80211_tx_h_encrypt`, `ieee80211_tx_h_calculate_duration`.
  - Queueing/scheduling uses `struct txq_info`, `struct fq`, CoDel callbacks, airtime/AQL logic in `ieee80211_next_txq()`, `ieee80211_txq_airtime_check()`, `ieee80211_txq_may_transmit()`.
  - Fast paths: cached header/key state in `ieee80211_check_fast_xmit()` and transmit via `ieee80211_xmit_fast()` / `__ieee80211_xmit_fast()`. 802.3 offload path via `ieee80211_subif_start_xmit_8023()`.
  - Feature flags and behavior pivots are heavily driven by `ieee80211_hw_check()` and ext features such as `HAS_RATE_CONTROL`, `SUPPORT_FAST_XMIT`, `AMPDU_AGGREGATION`, `HOST_BROADCAST_PS_BUFFERING`, `QUEUE_CONTROL`, `TX_AMSDU`, `NL80211_EXT_FEATURE_AQL`, `NL80211_EXT_FEATURE_AIRTIME_FAIRNESS`, plus vif types and MLO link-control flags.
- Dependencies/integration role:
  - Depends on internal mac80211 state/types from `ieee80211_i.h` and helpers from `driver-ops.h`, crypto modules (`wep.h`, `wpa.h`), mesh/rate/WME logic, Linux networking SKB/FQ/CoDel/GSO APIs, and cfg80211 regulatory/channel objects.
  - Integrates upward with netdev start_xmit entrypoints (`ieee80211_subif_start_xmit*`, monitor injection) and downward with driver callbacks (`drv_tx`, driver-managed txq dequeue). Exported helpers (`ieee80211_tx_prepare_skb`, `ieee80211_tx_dequeue`, beacon/template builders, control-port TX helpers, PS/null/probe frame builders) make this file a key ABI surface for mac80211 drivers.
- Risks:
  - Very stateful concurrency: RCU, per-sta spinlocks, fq locks, queue-stop locks, timers, and pending queues all interact; subtle ordering bugs can corrupt sequence/key/PS behavior.
  - Fast-xmit explicitly relies on out-of-band invalidation; missing calls to `ieee80211_check_fast_xmit()` / `ieee80211_clear_fast_xmit()` when assumptions change can produce stale headers/keys.
  - Security-sensitive branches: `KEY_FLAG_TAINTED`, MFP handling, control-port exceptions, unauthorized-port drops, and SW/HW crypto split are easy regression points.
  - MLO/AP-VLAN/mesh paths add many address/link-ID special cases; incorrect link selection or address layout would silently misroute frames.
  - Fragmentation/A-MSDU/AMPDU interactions are guarded, but the code shows multiple “should not happen” warnings, indicating driver or caller misuse can still reach dangerous states.
- Study notes:
  - Read in layers: `__ieee80211_subif_start_xmit()`/`ieee80211_xmit()` for ingress, `invoke_tx_handlers_*()` for per-packet transforms, `ieee80211_tx_dequeue()` for txq dequeue-time processing, then the beacon/template helpers separately.
  - The file mixes legacy slow path, txq-deferred path, and hardware-encap/fast-xmit path; understanding which flags skip which handlers is more important than memorizing individual helpers.
  - For MLO/U-APSD/PS behavior, follow `info->control.flags`, `info->flags`, and `tx->flags`; they are the control plane across almost all branches.

## `sources/bpf-next/net/mac80211/uhr.c`

- Purpose: minimal UHR capability translation helper from received IE format into per-station capability state.
- Important symbols/configuration:
  - Sole function: `ieee80211_uhr_cap_ie_to_sta_uhr_cap()`.
  - Inputs: vif context (`sdata`), band capabilities (`sband`), parsed IE pointer/length (`uhr_cap`, `uhr_cap_len`), destination link STA (`link_sta`).
  - It clears `link_sta->pub->uhr_cap`, rejects unsupported vif/band combinations via `ieee80211_get_uhr_iftype_cap_vif()`, marks `has_uhr = true`, copies MAC capability bits directly, and selects PHY capability data through `ieee80211_uhr_phy_cap(uhr_cap, from_ap)` where `from_ap` depends on station-mode vs AP-origin interpretation.
- Dependencies/integration role:
  - Depends on internal declarations from `ieee80211_i.h` plus helpers for UHR capability lookup/parsing.
  - Acts as a narrow parser/adapter in station capability population, likely during association/peer capability processing; it writes into the public station capability struct used elsewhere in mac80211.
- Risks:
  - `uhr_cap_len` is currently unused in the visible code, so bounds/format validation must occur earlier; otherwise this helper assumes `uhr_cap` is already structurally valid.
  - The `from_ap` switch changes PHY capability extraction semantics; wrong vif-type assumptions would populate the wrong half/view of the IE.
- Study notes:
  - This file is intentionally tiny and not self-validating. To understand correctness, the next files to inspect would be the UHR IE parser/definitions and all callers that guarantee `uhr_cap` length and layout before this translation step.
