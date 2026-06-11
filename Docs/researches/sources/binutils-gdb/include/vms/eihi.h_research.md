# Research: sources/binutils-gdb/include/vms/eihi.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eihi.h`
- Purpose: external format of Extended Image Identification data.
- Important symbols: version constants `EIHI__K_MAJORID`/`MINORID`; `struct vms_eihi` contains link time plus fixed-width image/linker/build identity strings.
- Integration role: `eihd.h` exposes `imgidoff`, which likely targets this structure.
- Dependencies: none at C level; semantic consumers need VMS timestamp/string conventions.
- Risks/study notes: names/IDs are fixed-width byte arrays, not guaranteed NUL-terminated C strings.
