# Research: sources/bpf-next/arch/arm/kernel/module-plts.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/module-plts.c`
- Purpose: module loader support for ARM Procedure Linkage Table entries when branch relocations exceed architectural range.
- Important symbols/config: `PLT_ENT_LDR`, `fixed_plts[]`, `get_module_plt()`, relocation sort helpers `cmp_rel()`/`duplicate_rel()`, section sizing in `module_frob_arch_sections()`, `in_module_plt()`.
- Dependencies: module ELF section metadata, ARM/Thumb opcode helpers, optional dynamic ftrace fixed entries.
- Integration role: pre-sizes `.plt`/`.init.plt`, preallocates fixed ftrace PLTs, deduplicates common relocation targets, and returns PLT stub addresses during relocation.
- Risks: section sizing depends on relocation sorting and duplicate detection heuristics; range problems around `.ARM.exidx` are handled specially only under certain configs.
- Study notes: duplicate elimination only assumes sorted relocations and zero-addend encodings, so non-zero-addend duplicates may still be emitted.
