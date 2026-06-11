# Research: sources/binutils-gdb/include/vms/esrf.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/esrf.h`
- Purpose: external layout for an Extended GSD Global Symbol Reference.
- Important symbols: `struct vms_esrf` is just `vms_egsy header` plus `namlng` and `name[31]`; `ESRF__B_NAMLNG` gives the field offset.
- Dependencies: requires `egsy.h` definitions via include order.
- Integration role: symbol-reference counterpart to the definition records in `esdf*.h`.
- Risks/study notes: minimal payload means almost all semantics live in `header.flags` and the symbol name.
