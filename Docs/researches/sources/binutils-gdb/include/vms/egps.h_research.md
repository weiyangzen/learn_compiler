# Research: sources/binutils-gdb/include/vms/egps.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/vms/egps.h`
- Purpose: external Alpha VMS Extended Program Section Definition record layout.
- Important symbols: `struct vms_egps` and section property flags `EGPS__V_*` for relocatability, sharing, writability, executability, conditional storage, 64-bit allocation, etc.
- Integration role: used to describe psect contributions in VMS object/module processing.
- Risks/study notes: fixed 31-byte name field plus explicit `namlng` means names are not guaranteed NUL-terminated; flag semantics are cumulative and format-specific.
