# Research: sources/binutils-gdb/include/som/reloc.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/som/reloc.h`
- Purpose: symbolic constants for SOM relocation/fixup request types.
- Important symbols: `R_*` constants for no-reloc, pc-relative modes, DP-relative, PLT/DLT, code/data expressions, unwind/comment markers, and reserved slots.
- Integration role: decoder/encoder logic can map numeric relocation records to semantics without hardcoding literals.
- Risks/study notes: this is definition-only; actual operand widths/semantics come from format docs or relocation handlers, not from the header.
