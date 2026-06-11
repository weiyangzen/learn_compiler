# Research: sources/binutils-gdb/bfd/coff-aarch64.c

Source group: `group-000088-c1705499372f`
Grouped report: `Docs/researches/groups/group-000088-c1705499372f_research.md`

## `sources/binutils-gdb/bfd/coff-aarch64.c`
- Purpose: COFF/PE AArch64 backend with relocation howtos, relocation application logic, and target-vector definitions.
- Important symbols/configuration: guarded by `#ifndef COFF_WITH_PE`; special reloc handlers `coff_aarch64_rel21_reloc`, `coff_aarch64_po12l_reloc`, `coff_aarch64_addr32nb_reloc`, `coff_aarch64_secrel_reloc`; howto table entries for `IMAGE_REL_ARM64_*`; lookup functions `coff_aarch64_reloc_type_lookup`, `coff_aarch64_reloc_name_lookup`, `coff_aarch64_rtype_lookup`; PE linker relocation pass `coff_pe_aarch64_relocate_section`; `coff_aarch64_new_section_hook`; target vectors including optional bigobj variant.
- Dependencies: COFF internals, PE headers/data (`pe_data(...)->pe_opthdr.ImageBase`), `coffcode.h`, generic COFF relocation/linking helpers, AArch64 relocation enums from `coff/aarch64.h`.
- Integration role: this is the AArch64 PE/COFF implementation used by assembler, linker, and relocation-aware tools. It translates generic BFD relocation codes to COFF types, decodes immediate fields inside instructions, and rewrites them during final link or relocatable flows.
- Risks: many relocations are split-field/instruction-specific, so off-by-bit errors are high impact; comments explicitly say `ld -r` is “punted” in some cases and may mishandle addend adjustments; unsupported/non-PE outputs trigger dangerous reloc errors; several paths mutate `rel->r_type` to `ABSOLUTE` after fixup, so ordering assumptions matter.
- Study notes: study the two layers separately: howto metadata for single-reloc operations, then `coff_pe_aarch64_relocate_section` for PE final-link rewriting. The distinction between `output_bfd == NULL`, `!= abfd`, and `== abfd` is central.
