# Research: sources/binutils-gdb/include/mach-o/arm64.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/mach-o/arm64.h`
- Purpose: defines Mach-O ARM64 relocation numbers for BFD.
- Important symbols/config: covers unsigned/subtractor relocations, `BRANCH26`, page/pageoff relocations, GOT/TLVP variants, and `ADDEND`.
- Dependencies/integration: used when decoding or emitting ARM64 Mach-O fixups; complements the generic relocation record format in `external.h`.
- Risks: ARM64 relocations are semantically dense; confusing page vs pageoff or GOT vs non-GOT relocations would mis-handle linker semantics.
- Study notes: useful to map these names against Apple’s ARM64 ADRP/ADD/LDR relocation patterns.
