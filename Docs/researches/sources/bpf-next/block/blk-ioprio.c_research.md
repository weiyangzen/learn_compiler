# Research: sources/bpf-next/block/blk-ioprio.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-ioprio.c`
- Purpose: blkcg policy that rewrites `bio->bi_ioprio` by cgroup policy, including writeback I/O that `ioprio_set()` does not cover.
- Important symbols: `enum prio_policy`, `policy_name[]`, `struct ioprio_blkcg`, `blkcg_set_ioprio()`, and `ioprio_files[]` exposing `prio.class`.
- Config surface: `prio.class` accepts `no-change`, `promote-to-rt`, `restrict-to-be`, `idle`, `none-to-rt`. `ioprio_set_prio_policy()` uses `sysfs_match_string()` and stores the enum directly.
- Enforcement: `blkcg_set_ioprio()` is a leaf helper called on bios. RT promotion sets RT class level 4 for non-RT requests; the BE/IDLE path uses `max_t()` over encoded priorities so the cgroup policy can only reduce priority or fill in `IOPRIO_CLASS_NONE`.
- Integration role: pure blkcg policy registration with per-cgroup `cpd` allocation/free; no rq-qos and no queue-specific state.
- Risks: enum values intentionally overlap with I/O priority class values in the BE/IDLE path, so future enum changes would be easy to break. `POLICY_NONE_TO_RT` is only an alias in logic, not in stored value.
- Study notes: read this together with `blk-ioprio.h`; the runtime hook is just one function, so most of the file is policy plumbing.
