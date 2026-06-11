# Research: sources/binutils-gdb/bfd/elfxx-kvx.h

Source group: `group-000134-dcc119a6ffea`
Grouped report: `Docs/researches/groups/group-000134-dcc119a6ffea_research.md`

## `sources/binutils-gdb/bfd/elfxx-kvx.h`
- Purpose: header for KVX backend services spanning stub generation, relocation addend insertion, and ELF core-note decoding.
- Important symbols: ELF64 and ELF32 stub-generation entry points (`*_setup_section_lists`, `*_next_input_section`, `*_size_stubs`, `*_build_stubs`), `_bfd_kvx_elf_put_addend`, `kvx_elf32_init_stub_bfd`, `kvx_elf64_init_stub_bfd`, `_bfd_kvx_elf_grok_prstatus`, `_bfd_kvx_elf_grok_psinfo`.
- Integration role: this header binds KVX-specific linker support into the generic BFD/ELF backend by exposing both relocation-write helpers and target-specific stub-building hooks.
- Dependencies: includes `bfd.h`, `elf-bfd.h`, and `stdint.h`; the prototypes show that KVX stub logic integrates directly with `bfd_link_info`, `bfd_section`, and stub BFD creation.
- Configuration: macro aliases `elf_backend_grok_prstatus` and `elf_backend_grok_psinfo` register the KVX note parsers as the backend implementations used by ELF core-file handling.
- Risks/study notes: most behavior is elsewhere, but this header makes clear that KVX support spans more than relocations: linker stub generation and postmortem/core-file ingestion are part of the same backend surface.
