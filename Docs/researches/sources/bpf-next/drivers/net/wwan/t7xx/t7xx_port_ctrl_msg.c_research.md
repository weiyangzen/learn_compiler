# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_ctrl_msg.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_ctrl_msg.c`
- Purpose: Control-port receive thread and control-message parser for handshake, exception, and port-enumeration messages.
- Important symbols: `struct port_msg`, `control_msg_handler()`, `fsm_ee_message_handler()`, `t7xx_port_enum_msg_handler()`, `port_ctl_rx_thread()`, `ctl_port_ops`.
- Dependencies/integration: Feeds the FSM with HS2 and exception events, toggles ports through `t7xx_port_proxy_chl_enable_disable()`, and sends control replies back via `t7xx_port_send_ctl_skb()`.
- Risks: `CTL_ID_PORT_ENUM` handling sends an ACK/NACK but does not free the SKB in this path; ownership depends on lower layers and is worth verifying in surrounding code. The RX thread is single-consumer and bounded by `CTRL_QUEUE_MAXLEN`.
- Study notes: This is the textual protocol parser for the modem control plane. Port enumeration checks version plus head/tail patterns before enabling channels.
