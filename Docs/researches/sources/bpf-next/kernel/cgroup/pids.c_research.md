# Research: sources/bpf-next/kernel/cgroup/pids.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/pids.c`
- Purpose: hierarchical task-count limiting controller enforcing `fork()` failures when a cgroup or ancestor exceeds `pids.max`.
- Important symbols/configuration: `struct pids_cgroup` with `counter`, `limit`, `watermark`, event files; constants `PIDS_MAX` and `"max"`; charge paths `pids_try_charge()`, `pids_uncharge()`, migration helpers `pids_can_attach()/cancel_attach()`, fork hooks `pids_can_fork()/cancel_fork()/release()`, interface files `max/current/peak/events/events.local`, subsystem `pids_cgrp_subsys`.
- Dependencies: cgroup core attach/fork/release hooks, atomic64 accounting, task CSS lookup, root flags for event semantics.
- Integration role: lightweight process-count enforcement for both v1 and v2, with slightly different visible files and event semantics.
- Risks: attach path intentionally violates limits temporarily by using `pids_charge()`/`pids_uncharge()` to keep migration reversible; counters are hierarchical and include descendants, so organizational moves can leave `current > max`; event routing differs between legacy and default hierarchies.
- Study notes: watermark updates are intentionally racy; the root is excluded from charging loops by iterating while `parent_pids(p)` is non-NULL.
