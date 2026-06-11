# Research: sources/binutils-gdb/bfd/elf32-metag.h

Source group: `group-000110-58ee597501a7`
Grouped report: `Docs/researches/groups/group-000110-58ee597501a7_research.md`

## `sources/binutils-gdb/bfd/elf32-metag.h`
- Purpose: small public header for the Meta backend’s stub-management interface.
- Important symbols/configuration: declares `elf_metag_setup_section_lists`, `elf_metag_next_input_section`, `elf_metag_size_stubs`, and `elf_metag_build_stubs`.
- Dependencies: requires `bfd`, `struct bfd_link_info`, `asection`, and `bfd_signed_vma` types from the surrounding BFD headers included before this header is used.
- Integration role: provides the externally visible entry points used by linker orchestration code to prepare section grouping, feed input-section order, size stub sections, and finally emit stub contents.
- Risks: the header exposes only the stub pipeline, not the backend’s internal state types, so callers must obey the expected call order established in `elf32-metag.c`. There is no inline documentation on sequencing or ownership.
- Study notes: pair this header with the stub-related block in `elf32-metag.c`; these declarations are the narrow control surface for the much larger internal stub-generation system.
