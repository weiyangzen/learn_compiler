# Research: sources/binutils-gdb/bfd/elf-solaris2.h

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-solaris2.h`
- Purpose: companion header for Solaris 2 ELF support, exposing the symbol list and a conditional hook/helper surface.
- Important symbols/config: `elf_solaris2_global_syms[]`; inline `is_solaris2_abi_global_sym` does linear string matching; when `OBJ_MAYBE_ELF_SOLARIS2` is unset, the hook compiles to a no-op inline stub.
- Dependencies/integration: designed so generic code can always call `elf_solaris2_add_symbol_hook` without scattering ifdefs.
- Risks: exact-string matching means any ABI aliasing or alternate naming convention is out of scope.
- Study notes: this file is mostly build-configuration plumbing around the real behavior in `elf-solaris2.c`.
