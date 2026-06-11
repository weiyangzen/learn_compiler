# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_switchdev.h

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_switchdev.h`
- Purpose: public interface for Prestera switchdev and bridge-port attach/detach.
- Important symbols: switch-scoped init/fini and bridge join/leave APIs.
- Dependencies: external definitions for `struct prestera_switch`, `struct prestera_port`, `struct net_device`, `struct netlink_ext_ack`.
- Integration role: used by the broader Prestera driver to expose bridge membership transitions and initialize switchdev support.
- Risks: all policy detail is hidden in the `.c` file; callers must preserve correct bridge lifecycle ordering.
- Study notes: the surface area is intentionally narrow despite the large amount of internal state in `prestera_switchdev.c`.
