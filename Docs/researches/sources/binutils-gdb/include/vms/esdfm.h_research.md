# Research: sources/binutils-gdb/include/vms/esdfm.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/esdfm.h`
- Purpose: defines the masked-version variant of extended symbol definition records.
- Important symbols: `struct vms_esdfm` duplicates the common symbol header fields inline, then adds `value`, `psindx`, `version_mask`, and name storage.
- Integration role: matches `EGSD__C_SYMM` from `egsd.h`.
- Dependencies: semantically close to `egsy.h`, but notably does not reuse `struct vms_egsy`; layout compatibility is maintained manually.
- Risks/study notes: duplicated header fields increase drift risk if the base symbol header ever changes.
