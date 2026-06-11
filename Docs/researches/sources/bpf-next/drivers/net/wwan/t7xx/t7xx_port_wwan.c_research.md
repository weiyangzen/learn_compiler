# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_wwan.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_wwan.c`
- Purpose: WWAN-port backend for AT/MBIM/ADB/MIPC/Fastboot-style ports. Creates/removes WWAN core ports, enforces channel enable state, fragments fastboot writes, and forwards RX/TX between WWAN core and t7xx ports.
- Important symbols: `wwan_ops`, `t7xx_port_wwan_tx()`, `t7xx_port_fastboot_tx()`, `t7xx_port_ctrl_tx()`, `t7xx_port_wwan_recv_skb()`, `wwan_sub_port_ops`.
- Dependencies/integration: Uses WWAN core `wwan_create_port()/wwan_remove_port()/wwan_port_rx()`, FSM state checks, and the generic port send helpers from `t7xx_port_proxy.c`.
- Risks: `t7xx_port_ctrl_tx()` clones and transmits each frag-list skb independently; correctness depends on frag-list structure produced by WWAN core writes. RX drops packets when the port is unopened or channel-disabled, by design.
- Study notes: Fastboot bypasses CCCI framing via `t7xx_port_send_raw_skb()`, while other WWAN ports use normal CCCI-wrapped `t7xx_port_send_skb()`.
