# Research: sources/binutils-gdb/include/vms/dst.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/vms/dst.h`
- Purpose: Alpha VMS Debug Symbol Table external record definitions and record-type constants.
- Important symbols: common `vms_dst_header`; many record type IDs (`DST__K_MODBEG`, `RTNBEG`, `LINE_NUM`, etc.); associated record structs; type-spec and value-spec flag constants.
- Integration role: central schema for VMS debug-info parsing, especially module/routine boundaries, line tables, source correlation, labels, and type records.
- Risks/study notes: many records are variable-length with trailing ASCIC strings not represented in fixed structs; parsing depends heavily on record type and embedded mini-encodings like `pcline_command` and `vflags`.
