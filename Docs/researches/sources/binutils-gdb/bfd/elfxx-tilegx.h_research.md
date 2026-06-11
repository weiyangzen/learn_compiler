# Research: sources/binutils-gdb/bfd/elfxx-tilegx.h

Source group: `group-000137-6f5dc88102b3`
Grouped report: `Docs/researches/groups/group-000137-6f5dc88102b3_research.md`

## `sources/binutils-gdb/bfd/elfxx-tilegx.h`

Purpose: public internal header for the TILE-Gx ELF backend. It exposes the backend hook surface consumed by the generic BFD/ELF framework and other TILE-Gx backend glue code.

Important symbols/configuration:
- Declares all exported backend entry points with `ATTRIBUTE_HIDDEN`, including relocation lookup (`tilegx_reloc_type_lookup`, `tilegx_reloc_name_lookup`), relocation classification (`tilegx_reloc_type_class`), link hash creation, dynamic section lifecycle hooks, relocation execution, GC marking, PLT symbol calculation, and final dynamic symbol/section emission.
- Includes `elf/common.h` and `elf/internal.h`, so consumers get ELF core types such as `Elf_Internal_Rela`, `Elf_Internal_Sym`, `elf_reloc_cookie`, and relocation-class enums.

Dependencies:
- Tied directly to BFD internal type system: `bfd`, `asection`, `arelent`, `bfd_link_info`, `elf_link_hash_entry`, and ELF internal relocation/symbol structs.
- Its declarations match implementations in `elfxx-tilegx.c`; the header is effectively the contract between generic ELF backend plumbing and TILE-Gx-specific code.

Integration role:
- Defines the callable backend API expected during ELF link stages: relocation scanning, section sizing, relocation application, garbage collection, PLT/GOT finishing, and private-data merge validation.
- Keeps the TILE-Gx backend modular: users of this header do not need visibility into the file-local structures or helper routines in the `.c` file.

Risks:
- This header has no structural guards or comments beyond declarations, so correctness depends on signatures staying synchronized with the implementation and the backend registration site.
- Since most declarations are linker hook entry points, even small prototype drift would cause compile-time or subtle ABI-internal breakage.

Study notes:
- Read this header first to get the backend’s external surface, then map each declared hook to its implementation in `elfxx-tilegx.c`.
- The most central hooks for understanding behavior are `tilegx_elf_check_relocs`, `tilegx_elf_late_size_sections`, `tilegx_elf_relocate_section`, `tilegx_elf_finish_dynamic_symbol`, and `tilegx_elf_finish_dynamic_sections`.
