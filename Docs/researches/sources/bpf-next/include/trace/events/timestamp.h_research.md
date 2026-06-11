# Research: sources/bpf-next/include/trace/events/timestamp.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/timestamp.h`
- Purpose: traces inode ctime mutation paths, nanosecond exchange behavior, and combined ctime/mtime fill operations.
- Important symbols/config: `ctime` event class underlies `inode_set_ctime_to_ts` and `ctime_xchg_skip`; `ctime_ns_xchg` decodes `I_CTIME_QUERIED` through `CTIME_QUERIED_FLAGS`.
- Dependencies/integration: depends on inode/superblock identity fields and `timespec64`; aimed at filesystem timestamp correctness/debugging.
- Risks/study notes: printed inode identity includes major/minor/inode/generation, which is stable for correlation; ctime flag packing in `ctime_ns_xchg` is subtle and worth reading as a storage/encoding hint.
