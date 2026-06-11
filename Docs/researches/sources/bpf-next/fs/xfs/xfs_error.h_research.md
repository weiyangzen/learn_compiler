# Research: sources/bpf-next/fs/xfs/xfs_error.h

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_error.h`
- Purpose: declares error-reporting APIs, convenience macros, errortag APIs/macros, and panic-tag constants.
- Important symbols: `XFS_ERROR_REPORT`, `XFS_CORRUPTION_ERROR`, error-level constants, debug errortag wrappers, and `XFS_PTAG_*` bitmask definitions.
- Integration role: shared public header for both corruption reporting and debug injection control.
- Study notes: non-DEBUG builds turn errortag APIs into stubs; panic tags define classes of alerts that can be elevated externally.
