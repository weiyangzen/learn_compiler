# Research: sources/bpf-next/arch/arm64/kernel/module-plts.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/module-plts.c`
Purpose: arm64 module PLT and veneer management for out-of-range branches and erratum-specific ADRP veneers. Important symbols are `get_plt_entry()`, `module_emit_plt_entry()`, `module_emit_veneer_for_adrp()`, relocation sort/count helpers, and `module_frob_arch_sections()`. Dependencies include AArch64 instruction encoders, ELF relocation metadata, module section layout, ftrace trampoline sections, and optional erratum `843419` handling. Integration role: it sizes/creates executable PLT sections before relocation and provides runtime targets for module relocations that BL/ADRP cannot directly encode. Risks are duplicate-detection assumptions based on sorted relocations, PLT slack calculations around forbidden ADRP offsets, and incorrect section alignment causing erratum exposure. Study notes: read `count_plts()` and `module_frob_arch_sections()` together; they explain why sections are rewritten to `SHT_NOBITS`.
