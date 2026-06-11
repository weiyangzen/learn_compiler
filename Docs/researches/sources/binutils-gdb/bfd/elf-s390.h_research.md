# Research: sources/binutils-gdb/bfd/elf-s390.h

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-s390.h`
- Purpose: tiny ABI-facing header that defines S/390 linker parameters shared between `ld` and `bfd`.
- Important symbols/config: `struct s390_elf_params` currently exposes only `pgste` (“tell the kernel to allocate 4k page tables”); `bfd_elf_s390_set_options` is the exported option bridge.
- Dependencies/integration: intended as a low-friction interface layer between command-line option handling and backend configuration.
- Risks: no validation or semantics are visible here; all behavior depends on the unseen implementation of `bfd_elf_s390_set_options`.
- Study notes: this file is purely interface surface, so actual impact should be studied where the setter is consumed.
