# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_core.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_core.c`
- Purpose: RSI core transmit scheduling and packet queuing, including WMM-style weighted contention and mac80211 TX entry handling.
- Important symbols: `rsi_core_qos_processor()`, `rsi_core_xmit()`, queue helpers, `rsi_find_sta()`, `rsi_get_vif()`, and the backoff/weight functions `rsi_determine_min_weight_queue()`, `rsi_recalculate_weights()`, `rsi_get_num_pkts_dequeue()`, `rsi_core_determine_hal_queue()`.
- Implementation details: management/beacon queues preempt data; data queues use per-queue weights and contention flags, with TXOP-based burst sizing for VO/VI. `rsi_core_xmit()` classifies frames, fills driver-private TX metadata, may start BA sessions, and enqueues into software queues.
- Dependencies: descriptor preparation and send routines from `rsi_91x_hal.c`, coexistence wrapper, mac80211 queue/BA APIs, and RSI common state.
- Integration role: central TX scheduler between mac80211 and the lower bus/HAL layers, controlling queue stop/wake behavior and host-side fairness.
- Risks: correctness depends on shared queue state and `tx_lock`; queue-stop/watermark behavior is manual; TX is blocked entirely when WoWLAN is enabled or FSM is not `FSM_MAC_INIT_DONE`.
- Study notes: this file is the best place to understand RSI host-side QoS policy; the packet path is `mac80211 -> rsi_core_xmit -> software queue -> rsi_core_qos_processor -> HAL/bus send`.
