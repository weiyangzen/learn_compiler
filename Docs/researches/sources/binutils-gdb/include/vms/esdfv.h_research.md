# Research: sources/binutils-gdb/include/vms/esdfv.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/esdfv.h`
- Purpose: defines the vectored-symbol variant of extended symbol definition records.
- Important symbols: `struct vms_esdfv` mirrors `esdfm.h` but replaces `version_mask` with `vector`.
- Integration role: corresponds to `EGSD__C_SYMV` in `egsd.h`.
- Dependencies: same manual duplication of the common symbol header as `esdfm.h`.
- Risks/study notes: because `vector` is only a raw 32-bit field here, the meaning of the vector entry/index must be resolved in higher-level code.
