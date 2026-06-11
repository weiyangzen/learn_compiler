# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port.h`
- Purpose: Abstract port model for CLDMA-multiplexed control/data channels exposed as WWAN ports, logging, or internal control endpoints.
- Important symbols: `enum port_ch` channel IDs, `struct port_ops`, `struct t7xx_port_conf`, `struct t7xx_port`, send/alloc helpers (`t7xx_port_send_skb`, `t7xx_port_send_ctl_skb`, `t7xx_ctrl_alloc_skb`).
- Dependencies/integration: Ports sit above CLDMA queues and below WWAN core. The channel namespace encodes peer direction and drives lookup in `t7xx_port_proxy.c`.
- Risks/study notes: TX and RX are intentionally asymmetric: TX is direct-to-queue, RX is queued per port. Sequence-number tracking (`seq_nums`) is per-port and used for warning/reporting, not hard enforcement.
