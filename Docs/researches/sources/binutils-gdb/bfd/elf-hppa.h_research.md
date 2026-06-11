# Research: sources/binutils-gdb/bfd/elf-hppa.h

Source group: `group-000098-86be8b938d22`
Grouped report: `Docs/researches/groups/group-000098-86be8b938d22_research.md`

## `sources/binutils-gdb/bfd/elf-hppa.h`

Purpose: shared PA-RISC ELF backend support used by both 32-bit and 64-bit BFD targets. It defines relocation howto metadata, maps generic/assembler relocation inputs to PA-specific ELF relocation types, and provides PA-specific section/header/write helpers.

Important symbols/configuration:
- `ARCH_SIZE` macro remaps several functions/macros to 32-bit or 64-bit variants (`ELF_R_TYPE`, `elf_hppa_reloc_final_type`, `elf_hppa_final_link`, etc.).
- `elf_hppa_howto_table`: the central relocation descriptor table, indexed by PA ELF relocation number and built with `HOWTO`.
- `elf_hppa_reloc_final_type`: converts a base relocation plus instruction `format` and selector `field` into the actual PA relocation type; this is the core semantic mapper.
- `bfd_elf_hppa_gen_reloc_type`: allocates a relocation-type array for callers that want BFD relocs derived from a generic/base form.
- Lookup/translation helpers: `elf_hppa_info_to_howto`, `elf_hppa_info_to_howto_rel`, `elf_hppa_reloc_type_lookup`, `elf_hppa_reloc_name_lookup`.
- Backend behavior helpers: `elf_hppa_is_local_label_name`, `elf_hppa_fake_sections`, `elf_hppa_final_write_processing`, `elf_hppa_sort_unwind`, `elf_hppa_action_discarded`.

Dependencies/integration:
- Depends on PA relocation enums/selectors (`R_PARISC_*`, `R_HPPA_*`, `e_fsel`, `e_lsel`, etc.) and BFD `HOWTO`/ELF relocation infrastructure.
- `elf_hppa_fake_sections` encodes ABI quirks for `.PARISC.unwind`, including `sh_type`, `sh_info`, and `sh_entsize`.
- `elf_hppa_final_write_processing` updates ELF header flags from `bfd_get_mach`.
- `elf_hppa_sort_unwind` postprocesses `.PARISC.unwind` contents before final output.

Risks:
- `elf_hppa_reloc_final_type` is a dense switch matrix with many `R_PARISC_NONE` fallbacks; unsupported selector/format combinations silently degrade to “no relocation” at this layer.
- The file codifies historical ABI quirks rather than abstract rules; comments explicitly call some behavior hacks or unclear.
- `elf_hppa_info_to_howto` uses `ELF32_R_TYPE`, while `elf_hppa_info_to_howto_rel` uses `ELF_R_TYPE`; consumers must choose the correct one for class/format.
- The unwind-section typing and `sh_entsize = 4` behavior are historical and not obviously self-consistent from the comments.

Study notes:
- The howto table is data-driven ABI surface; the function logic mainly decides which table entry applies.
- For PA-RISC, field selectors materially change relocation kind, not just relocation arithmetic. That is the main concept to internalize.
- `.PARISC.unwind` handling is an important integration seam because it affects emitted section headers and final sort order.
