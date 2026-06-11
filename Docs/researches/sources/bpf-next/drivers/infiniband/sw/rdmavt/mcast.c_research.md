# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/mcast.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mcast.c`
Purpose: multicast membership tracking for QPs in `rdmavt`, using a per-port RB tree of multicast groups and RCU-protected QP lists.

Important symbols: `rvt_driver_mcast_init()`, `rvt_attach_mcast()`, `rvt_detach_mcast()`, `rvt_mcast_find()`, `rvt_mcast_tree_empty()`, and internal alloc/free helpers. `struct rvt_mcast` entries are keyed by MGID plus MLID.

Dependencies/integration: depends on `rvt_qp` lifetime helpers, per-port state in `rvt_ibport`, and device limits like `max_mcast_grp` and `max_mcast_qp_attach`. It is shared library code used by drivers exposing multicast-capable verbs.

Risks/study notes: detach waits on a refcounted grace condition in addition to RCU list deletion, so teardown logic is subtle. Return codes from `rvt_mcast_add()` are semantic (`EEXIST`, `ESRCH`, `EINVAL`, `ENOMEM`) and drive nuanced attach behavior.
