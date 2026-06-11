# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.c`
- Purpose: implements T7xx DPMAIF RX-side software rings and NAPI processing: BAT/fragment allocation, PIT parsing, skb assembly, buffer recycling, and RX stop/clear behavior.
- Important symbols/configuration: fixed ring sizes `DPMAIF_BAT_COUNT`, `DPMAIF_FRG_COUNT`, `DPMAIF_PIT_COUNT`; `t7xx_dpmaif_rx_buf_alloc()` and `t7xx_dpmaif_rx_frag_alloc()` populate BAT/frag BAT; `t7xx_dpmaif_napi_rx_poll()` is the NAPI entry; PIT parsing is split across helpers like `t7xx_dpmaif_parse_msg_pit()`, `t7xx_dpmaif_get_rx_pkt()`, `t7xx_dpmaif_get_frag()`, and `t7xx_dpmaif_rx_start()`.
- Dependencies/integration: depends on DPMAIF hardware helpers for BAT/PIT indices, T7xx PCI sleep-disable handshake, NAPI/GRO, and callback delivery into `t7xx_netdev` via `dpmaif_ctrl->callbacks->recv_skb()`.
- Risks/study notes: RX correctness depends on PIT sequence checking and careful BAT bitmap release/add accounting; shared BAT tables are recycled asynchronously through `bat_release_work`; fragmented packet assembly uses page frags and skb frags, so buffer ownership and DMA unmap order are critical.
