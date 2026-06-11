# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_netdev_ops.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_netdev_ops.c`
Implements most ndo operations: open/close, feature toggles, MTU/MAC/VLAN changes, stats, queue/IRQ sizing, channel/resource allocation, and RX mode scheduling. Important functions are `hinic3_open`, `hinic3_close`, `hinic3_setup_num_qps`, `hinic3_open_channel`, `hinic3_vport_up/down`, and `hinic3_set_features`; dependencies include NIC I/O, IRQ setup, RSS, VLAN/MAC mailbox helpers, and netdev core APIs. Its integration role is the operational control surface for the Linux netdevice. Risks include a likely bug where `hinic3_close` passes an uninitialized `qp_params` into `hinic3_uninit_qps`, plus complex resource symmetry across queue/IRQ/channel layers; study note: trace the open/close stack with `hinic3_main.c` and `hinic3_irq.c`.
