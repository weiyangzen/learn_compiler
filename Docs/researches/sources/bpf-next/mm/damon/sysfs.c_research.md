# Research: sources/bpf-next/mm/damon/sysfs.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/sysfs.c`
- Purpose: top-level DAMON admin sysfs interface for configuring kdamonds, contexts, targets, attrs, schemes, and runtime commands.
- Important symbols/config: object hierarchy rooted at `/sys/kernel/mm/damon/admin`; `enum damon_sysfs_cmd` and `damon_sysfs_cmd_strs`; builders like `damon_sysfs_build_ctx()` / `damon_sysfs_apply_inputs()`; runtime commands via the `state` file.
- Dependencies: kobject/sysfs APIs, PID/task lookup, DAMON core start/stop/call APIs, plus scheme helpers from `sysfs-common.h` / `sysfs-schemes.c`.
- Integration role: this is the main structured userspace control plane for DAMON, including starting/stopping workers and syncing runtime stats back to files.
- Risks: only one context per kdamond is supported and enforced in multiple places; many sysfs mutations return `-EBUSY` on lock contention instead of blocking; some validation is deferred until commit/start, so invalid intermediate sysfs state can exist temporarily.
- Study notes: the key path is `state_store()` -> `damon_sysfs_handle_cmd()`; for configuration, `damon_sysfs_build_ctx()` shows how the nested sysfs tree becomes a live `damon_ctx`.
