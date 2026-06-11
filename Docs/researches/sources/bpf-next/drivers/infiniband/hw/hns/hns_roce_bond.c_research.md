# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_bond.c

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_bond.c`
Purpose: implements RoCE bonding/group management across multiple HNS devices on the same bus, driven by netdevice bonding/LAG events.

Important symbols: global `roce_bond_xa` indexes per-bus `hns_roce_die_info`; `hns_roce_get_bond_grp()` resolves a bond group from a slave or upper device. Workqueue-driven state machine uses `bond_state` values such as `NOT_BONDED`, `IS_BONDED`, `SLAVE_CHANGE_NUM`, `SLAVE_CHANGESTATE`. `hns_roce_set_bond()`, `clear_bond()`, `slave_change_num()`, and `slave_changestate()` orchestrate client reinit/uninit and firmware bond commands via `hns_roce_cmd_bond()`. Netdevice notifier entrypoint is `hns_roce_bond_event()`.

Dependencies: bonding/LAG APIs, netdevice notifier framework, RDMA netdev binding helpers (`ib_device_get_by_netdev`, `ib_device_set_netdev`, `rdma_roce_rescan_port`), and hardware-facing bond helpers declared elsewhere.

Integration role: glues Linux bonding state to RDMA device registration, active-port selection, and firmware bond programming. Also supports suspend/resume and reset recovery.

Risks/study notes: concurrency is nontrivial; some paths use `bond_mutex`, others rely on delayed work and RCU. `get_upper_dev_from_ndev()` calls `dev_hold(upper_dev)` without a visible null check; safety depends on `netdev_master_upper_dev_get_rcu()` behavior. `main_hr_dev` can be reassigned during switch/recovery, so call sites must treat it as unstable across async work.
