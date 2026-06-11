# Research: sources/bpf-next/arch/m68k/68000/bootlogo-vz.h

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/m68k/68000/bootlogo-vz.h`
- Purpose: header-embedded boot logo asset for a `640x480` splash image.
- Important symbols/config: `splash_width`, `splash_height`, and `bootlogo_bits[]`, a 16-byte-aligned raw byte array via `__aligned(16)`.
- Dependencies: `linux/compiler.h` for the alignment attribute; otherwise this is pure data.
- Integration role: provides binary image payload for boot/display code in the 68000 tree.
- Risks/study notes: because this header defines a non-`static`, non-`const` global array, including it in multiple translation units would create multiple-definition risk and writable data footprint. The file is effectively generated asset data, not logic, so the main study value is how the asset is packaged for compilation.
