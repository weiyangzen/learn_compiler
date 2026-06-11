# Research: sources/bpf-next/tools/include/uapi/linux/stat.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/stat.h`
- Purpose: userspace ABI for file mode bits and the `statx(2)` extended metadata structure.
- Important symbols: classic `S_IF*`, `S_IS*`, permission bits, `struct statx_timestamp`, `struct statx`, `STATX_*` request/result bits, `STATX_ATTR_*`.
- Dependencies: `<linux/types.h>`.
- Integration role: lets tools use Linux-specific `statx` features such as birth time, mount ID, DIO alignment, subvolume ID, and atomic write constraints.
- Risks: fields are capability-gated by `stx_mask`; `STATX_ALL` is deprecated compatibility shorthand; struct contains reserved space for forward ABI growth and must not be assumed fully initialized outside mask bits.
- Study notes: file carefully distinguishes requested vs actually returned fields; `STATX_BASIC_STATS` mirrors legacy `stat`.
