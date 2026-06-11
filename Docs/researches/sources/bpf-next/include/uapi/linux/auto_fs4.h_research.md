# Research: sources/bpf-next/include/uapi/linux/auto_fs4.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/auto_fs4.h`
- Purpose: compatibility wrapper preserving the old `auto_fs4.h` include path.
- Important symbols/configuration: only includes `linux/auto_fs.h`.
- Dependencies/integration: no independent ABI; purely header aliasing.
- Risks: none beyond include-path compatibility assumptions.
- Study notes: useful signal that `auto_fs.h` subsumed the old v4 header.
