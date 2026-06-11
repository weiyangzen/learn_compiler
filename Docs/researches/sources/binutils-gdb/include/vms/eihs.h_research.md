# Research: sources/binutils-gdb/include/vms/eihs.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eihs.h`
- Purpose: external layout for the image symbols/debug table locator block.
- Important symbols: version constants and `struct vms_eihs` fields for VBN/size pairs of DST, GST, and DMT; offset macros `EIHS__L_*` provide fixed byte positions.
- Integration role: `eihd.h` points to symbol/debug data via `symdbgoff`; this structure is the directory for those tables.
- Risks/study notes: comments contain a small typo (“symtol”), but field names are clear; loaders must treat VBN and byte counts separately.
