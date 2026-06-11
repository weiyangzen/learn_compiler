# Research: sources/binutils-gdb/include/vms/eeom.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/vms/eeom.h`
- Purpose: external Alpha VMS Extended End Of Module record layout.
- Important symbols: completion codes `EEOM__C_*`, `struct vms_eeom`, and weak-transfer flag `EEOM__M_WKTFR`.
- Integration role: captures module-completion metadata including conditional linkage count and optional transfer address.
- Risks/study notes: `tfrflg` is a bitfield stored as a byte with separate macros, so consumers must mask manually.
