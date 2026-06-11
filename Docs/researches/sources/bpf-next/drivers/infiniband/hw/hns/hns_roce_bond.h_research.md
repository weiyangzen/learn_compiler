# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_bond.h

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_bond.h`
Purpose: bonding-specific constants, enums, and data structures for the HNS RoCE driver.

Important symbols: `ROCE_BOND_FUNC_MAX` is 4 slaves, `ROCE_BOND_NUM_MAX` is 2 bond groups per bus. `struct hns_roce_bond_group` stores upper device, main RDMA device, slave maps, active maps, TX/hash policy, notifier, mutex, and delayed work. `struct hns_roce_die_info` groups bond IDs and suspend state per PCI bus.

Dependencies: `linux/netdevice.h`, `net/bonding.h`, forward declarations for `hns_roce_dev` and `hnae3_handle`.

Integration role: ABI/internal contract between bonding implementation and the rest of the driver.

Risks/study notes: bus-local indexing is a core assumption. State transitions are explicit in `enum hns_roce_bond_state`; useful to read first before following `hns_roce_bond.c`.
