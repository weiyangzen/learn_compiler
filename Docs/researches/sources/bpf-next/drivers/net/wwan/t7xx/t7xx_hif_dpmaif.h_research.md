# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.h`
- Purpose: defines DPMAIF software control structures used above the raw hardware layer, including BAT bookkeeping, RX/TX queue state, ISR metadata, callback hooks, and exported helpers.
- Important symbols/configuration: `struct t7xx_skb_cb` stored in skb control buffer; `struct dpmaif_bat_request`, `struct dpmaif_rx_queue`, `struct dpmaif_tx_queue`, `struct dpmaif_ctrl`, `enum dpmaif_state`, `enum dpmaif_txq_state`, `struct dpmaif_callbacks`.
- Dependencies/integration: shared by DPMAIF core, RX, and TX modules plus the network layer that supplies `recv_skb`/`state_notify` callbacks.
- Risks/study notes: `bat_req`/`bat_frag` are shared resources with refcounting; RX queues carry NAPI state and sleep-lock coordination fields, showing that runtime PM and softirq processing are intertwined.
