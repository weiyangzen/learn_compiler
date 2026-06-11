# Research: sources/bpf-next/block/blk-ioprio.h

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-ioprio.h`
- Purpose: small feature gate for the cgroup I/O-priority hook.
- Important symbols: `blkcg_set_ioprio(struct bio *bio)` declaration, compiled only with `CONFIG_BLK_CGROUP_IOPRIO`.
- Integration role: lets generic block code call `blkcg_set_ioprio()` unconditionally while compiling to a no-op when the config is off.
- Risks: behavior disappears entirely behind config; callers must not rely on side effects beyond priority rewrite.
- Study notes: this header is ABI-relevant only as a compile-time contract, not a policy definition.
