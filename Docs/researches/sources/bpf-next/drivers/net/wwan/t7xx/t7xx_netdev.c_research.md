# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_netdev.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_netdev.c`
- Purpose: WWAN netdev/CCMNI integration for packet data. Registers WWAN ops, manages NAPI over shared DPMAIF RX queues, translates modem state transitions into netdev start/stop behavior, and forwards SKBs between DPMAIF and net devices.
- Important symbols: `t7xx_ccmni_open()/close()/start_xmit()`, NAPI control helpers, WWAN ops (`ccmni_wwan_ops`), modem-state notifier callback `t7xx_ccmni_md_state_callback()`, RX delivery `t7xx_ccmni_recv_skb()`, TX queue notifications `t7xx_ccmni_queue_state_notify()`.
- Dependencies/integration: Uses DPMAIF TX/RX APIs, WWAN core `wwan_register_ops()`, FSM notifier registration, runtime PM, and `T7XX_SKB_CB` metadata supplied by the lower datapath.
- Risks: Queue-state callbacks assume at least `ccmni_inst[0]` exists before manipulating TX queues; the code guards this in `t7xx_ccmni_queue_state_notify()` but `*_tx_*_notify()` themselves dereference that slot directly. NAPI enable path increments PM usage before `napi_schedule()`, so poll completion must balance it correctly in unseen RX code.
- Study notes: The data path is `start_xmit` -> `t7xx_dpmaif_tx_send_skb`; receive is DPMAIF NAPI poll -> callback `recv_skb` -> protocol set from `rx_pkt_type` -> `napi_gro_receive`.
