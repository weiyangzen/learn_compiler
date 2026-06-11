# Research: sources/bpf-next/net/sched/sch_teql.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sched/sch_teql.c`
Purpose: implements TEQL, a “true/trivial link equalizer” that creates synthetic `teqlN` master devices and matching qdiscs to round-robin traffic over multiple slave netdevices.

Important symbols/configuration:
- `struct teql_master` represents the virtual equalizer device plus slave qdisc ring and aggregate TX stats.
- `struct teql_sched_data` is per-slave-qdisc state: local skb queue, backpointer to master, and next-slave link.
- `teql_qdisc_init()` attaches a slave qdisc to a master, validates root-only use and device compatibility, and splices it into the circular slave list.
- `teql_master_xmit()` is the core transmit path: walk slave qdiscs, resolve neighbour/header state, try TX queue locking and transmit on an eligible slave, otherwise stop or drop.
- `teql_init()` allocates `max_equalizers` virtual devices and dynamically registers one qdisc ops table per device name.

Dependencies:
- netdevice core, neighbour/dst resolution, qdisc core, module param support, per-device queue state.

Integration role:
- Unlike normal qdiscs, this couples a qdisc implementation with creation of virtual master netdevices (`teql%d`).
- Slave devices are configured by attaching the master-named qdisc as their root.

Risks:
- Manual circular-list management over qdiscs is fragile.
- Neighbor/header resolution paths can return “retry later” semantics and drive unusual control flow.
- Behavior assumes active real devices that provide proper TX busy/EOI behavior; comments explicitly exclude some virtual-device cases.

Study notes:
- Understand the split architecture:
  - slave root qdiscs buffer packets
  - master virtual netdevice schedules and transmits across slaves
- `teql_master_xmit()` is the main function to study; the qdisc half is small.
