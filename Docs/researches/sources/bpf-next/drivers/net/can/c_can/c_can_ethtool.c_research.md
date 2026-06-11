# Research: sources/bpf-next/drivers/net/can/c_can/c_can_ethtool.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/c_can/c_can_ethtool.c`
- Purpose: minimal ethtool support for C_CAN, mainly ring parameter reporting.
- Important symbols: `c_can_get_ringparam()` populates max/pending RX/TX object counts from `struct c_can_priv`; `c_can_ethtool_ops` also exposes generic timestamp info via `ethtool_op_get_ts_info`.
- Dependencies: netdevice private state from `c_can.h`, CAN core setup done elsewhere.
- Integration role: small user-space introspection layer attached by `register_c_can_dev()`.
- Risks: it reports message-object counts, not descriptor rings in the NIC sense; tooling must interpret those values as hardware mailbox/object capacity.
- Study notes: tiny file, but it confirms how RX/TX object partitioning is surfaced externally.
