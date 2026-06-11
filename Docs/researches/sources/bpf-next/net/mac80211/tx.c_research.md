# Research: sources/bpf-next/net/mac80211/tx.c

Source group: `group-004097-7ec56bab036d`
Grouped report: `Docs/researches/groups/group-004097-7ec56bab036d_research.md`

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
