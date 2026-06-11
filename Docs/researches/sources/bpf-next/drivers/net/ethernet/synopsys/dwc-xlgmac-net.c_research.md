# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-net.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-net.c`
Netdev-facing runtime for XLGMAC: open/close, xmit, NAPI polling, shared/per-channel IRQ handling, queue stop/wake, restart work, MTU/features changes, VLAN hooks, and RX skb assembly. It ties together desc ops and hw ops, but `xlgmac_start()` ignores the return value of `hw_ops->init(pdata)`, PHY initialization is still a visible `TODO`, and restart work is scheduled from timeout/FBE paths without an obvious cancel path in close/remove.
