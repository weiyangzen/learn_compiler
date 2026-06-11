# Research: sources/binutils-gdb/bfd/elfxx-ia64.h

Source group: `group-000134-dcc119a6ffea`
Grouped report: `Docs/researches/groups/group-000134-dcc119a6ffea_research.md`

## `sources/binutils-gdb/bfd/elfxx-ia64.h`
- Purpose: public/private header for the IA-64 ELF backend helpers implemented in `elfxx-ia64.c`.
- Important symbols: declarations for `ia64_elf_reloc_type_lookup`, `ia64_elf_reloc_name_lookup`, `ia64_elf_lookup_howto`, `ia64_elf_relax_br`, `ia64_elf_relax_brl`, `ia64_elf_relax_ldxmov`, and `ia64_elf_install_value`.
- Integration role: exposes the reusable backend entry points to the rest of BFD/linker code while marking most of them `ATTRIBUTE_HIDDEN`, indicating internal linkage intent across the shared codebase rather than external API use.
- Dependencies: relies on BFD types such as `bfd`, `bfd_byte`, `bfd_vma`, `bfd_reloc_status_type`, and `bfd_reloc_code_real_type` coming from surrounding BFD headers.
- Configuration/ABI relevance: the header also declares `bfd_elf32_ia64_after_parse` and `bfd_elf64_ia64_after_parse`, signaling architecture-specific linker setup hooks split by ELF class.
- Risks/study notes: this header is thin, so correctness is dominated by the `.c` implementation; the main thing to study here is the boundary it establishes between generic ELF/BFD code and IA-64-specific relocation/relaxation mechanics.
