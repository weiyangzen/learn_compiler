# Research: sources/binutils-gdb/include/elf/arc.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/arc.h`
Purpose: ARC ELF ABI header that turns `arc-reloc.def` into the `elf_arc_reloc_type` enum and defines ARC-specific `e_flags`, section type, and object attribute tags. Important symbols include `EF_ARC_*` masks, machine IDs like `E_ARC_MACH_ARC700`/`EF_ARC_CPU_ARCV2HS`, OSABI constants, `SHT_ARC_ATTRIBUTES`, and `Tag_ARC_*` attribute IDs plus `TAG_CPU_*` values. Dependencies/integration: includes `elf/reloc-macros.h`, defines `ARC_RELOC_HOWTO` as `RELOC_NUMBER`, includes `arc-reloc.def`, then undefines the macro; consumers get a stable relocation enum plus ELF flag/attribute constants. Risks/study notes: ABI state is split between `e_flags` and attributes, and the “must never change” comments around machine IDs mean numeric compatibility matters more than source names.
