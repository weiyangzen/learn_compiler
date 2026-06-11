# Research: sources/binutils-gdb/include/vms/esgps.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/esgps.h`
- Purpose: external format of Extended Shared Program Section definitions.
- Important symbols: `struct vms_esgps` stores psect alignment, flags, allocation length, image offset base, symbol-vector offset/value, and a name; `ESGPS__V_*` defines psect attribute bits such as `LIB`, `REL`, `GBL`, `SHR`, `EXE`, `WRT`, `ALLOC_64BIT`.
- Integration role: corresponds to `EGSD__C_SPSC` in `egsd.h` and models shareable-image psect metadata.
- Risks/study notes: comments say these flags are “the same as EGPS flags”, so this file depends on an external convention not restated here; readers should preserve unknown bits.
