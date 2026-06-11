# Research: sources/bpf-next/include/linux/if_team.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_team.h`
- Purpose: internal API for the team network driver: port objects, per-CPU stats, mode operations, option plumbing, and TX-port lookup helpers.
- Important symbols: `struct team_pcpu_stats`, `struct team_port`, `struct team_mode_ops`, `struct team_option`, `struct team_mode`, `struct team`, helper predicates (`team_port_*`), `team_dev_queue_xmit()`, and registration APIs.
- Dependencies/integration: depends on netpoll, qdisc CB state, RCU/list/hash structures, and generic netdevice/LAG semantics.
- Risks: concurrency is central. Helpers use `READ_ONCE`, RCU lookups, and netpoll bypass. `team_dev_queue_xmit()` rewrites queue mapping from qdisc CB, so callers must supply correctly prepared skbs.
- Study notes: the subsystem is highly strategy-driven: mode ops define receive/transmit/port behavior, while options expose userspace-configurable knobs.
