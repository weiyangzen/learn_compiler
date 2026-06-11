# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_proxy.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_proxy.h`
- Purpose: Port-proxy shared types, CCCI/control-message wire formats, and exported router APIs.
- Important symbols: `struct port_proxy`, `struct ccci_header`, `struct ctrl_msg_header`, control IDs (`CTL_ID_HS1_MSG`, `CTL_ID_PORT_ENUM`, etc.), port enum constants, queue limits.
- Dependencies/integration: Used by port router, control-message handling, modem handshake, and WWAN sub-port code.
- Risks/study notes: `PORT_ENUM_VER_MISMATCH` is an on-wire error code, not a local errno. `queue_ports` and `rx_ch_ports` precompute lookup buckets but are only as correct as `t7xx_port_conf`.
