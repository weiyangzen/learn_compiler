# Research: sources/binutils-gdb/bfd/elf32-mcore.c

Source group: `group-000110-58ee597501a7`
Grouped report: `Docs/researches/groups/group-000110-58ee597501a7_research.md`

## `sources/binutils-gdb/bfd/elf32-mcore.c`
- Purpose: BFD ELF32 backend for Motorola MCore. It defines MCore relocation descriptors, maps generic BFD reloc codes/names to ELF relocation types, performs final section relocation, and registers target hooks/macros before including `elf32-target.h`.
- Important symbols/configuration: `mcore_elf_howto_raw` is the central ABI table; `mcore_elf_howto_init` populates sparse indexed lookup state in `mcore_elf_howto_table`. `mcore_elf_set_private_flags` and `mcore_elf_merge_private_bfd_data` manage `e_flags`. Target identity is set by `TARGET_BIG_NAME`, `TARGET_LITTLE_NAME`, `ELF_ARCH`, `ELF_MACHINE_CODE`, `elf_backend_rela_normal`, and `elf_backend_can_gc_sections`.
- Relocation handling: `mcore_elf_reloc_type_lookup`, `mcore_elf_reloc_name_lookup`, and `mcore_elf_info_to_howto` expose relocation metadata. `mcore_elf_relocate_section` resolves local/global symbols via generic ELF helpers, rejects unsupported relocations early, and has one architecture-specific relaxation-style path: `R_MCORE_PCRELJSR_IMM11BY2` temporarily rewrites `jsri` to `bsr`, reverting if relocation overflows.
- Dependencies: heavy use of generic BFD/ELF glue such as `_bfd_final_link_relocate`, `_bfd_elf_rela_local_sym`, `RELOC_FOR_GLOBAL_SYMBOL`, GC helpers, and vtable relocation hooks. Architecture constants come from `elf/mcore.h`.
- Integration role: this is a mostly thin backend layered on generic ELF linker machinery. It adds MCore-specific relocation semantics and special sections (`.ctors`, `.dtors`) but delegates most linking, overflow reporting, and GC traversal to common BFD code.
- Risks: private flag merge conflict handling is unfinished (`/* FIXME */`), so incompatible `e_flags` may not be diagnosed well. Some relocation types are explicitly known but unsupported (`PCRELIMM8BY4`, `PCRELIMM4BY2`). The howto table is lazily initialized through a sentinel entry, which assumes single-process initialization discipline.
- Study notes: trace `R_MCORE_*` definitions in `include/elf/mcore.h` and compare with `_bfd_final_link_relocate` expectations. The only materially custom relocation logic is the `PCRELJSR_IMM11BY2` branch rewrite; most other behavior is table-driven.
