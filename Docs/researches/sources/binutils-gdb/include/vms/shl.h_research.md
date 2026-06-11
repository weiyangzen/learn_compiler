# Research: sources/binutils-gdb/include/vms/shl.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/shl.h`
- Purpose: external format of a shareable-image list entry.
- Important symbols: `struct vms_shl` stores base VA, pointer back to corresponding SHL entry, GSMATCH `ident`, permanent context, size, flags, in-memory control-block address, and a fixed-width image name.
- Integration role: `eiaf.shlstoff`/`shrimgcnt` likely locate an array of these records during image activation.
- Risks/study notes: `size` in-record suggests format extensibility; readers should not assume the struct is frozen at compile-time size.
