# Research: sources/binutils-gdb/include/vms/eidc.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eidc.h`
- Purpose: models the “Ident Consistency check” external record.
- Important symbols: `struct vms_eidc` contains record header fields, a 4-byte `flags`, and a trailing variable-length `name[1]`; macros define flag bit layout such as `EIDC__V_BINIDENT`, `EIDC__V_IDMATCH_*`, `EIDC__V_ERRSEV_*`.
- Integration role: `EGSD__C_IDC` in `egsd.h` names this as one EGSD entry type.
- Dependencies: variable trailing content may encode entity name, object name, and ident string in ASCIC or binary form depending on flags.
- Risks/study notes: this is a classic flexible-array pre-C99 pattern; consumers must size from record length, not `sizeof(struct vms_eidc)`.
