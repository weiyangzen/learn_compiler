# Research: sources/binutils-gdb/bfd/elf-solaris2.c

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-solaris2.c`
- Purpose: Solaris 2 ELF link hook for pruning ABI-mandated global symbol names from shared-library symbol imports.
- Important symbols/config: `elf_solaris2_global_syms[]` lists `_DYNAMIC`, `_GLOBAL_OFFSET_TABLE_`, `_PROCEDURE_LINKAGE_TABLE_`, `_edata`, `_end`, `_etext`; `elf_solaris2_add_symbol_hook` nulls those names when reading dynamic libraries.
- Dependencies/integration: used during symbol ingestion; depends on `is_solaris2_abi_global_sym` from the companion header and on `DYNAMIC` file flag checks.
- Risks: behavior is intentionally name-based and unconditional for matching shared-library symbols; it can affect dependency retention and symbol visibility in ways that are easy to miss without understanding the Solaris ABI rationale in the comment.
- Study notes: the main motivation here is avoiding accidental retention of as-needed shared libraries due to crt references to these special symbols.
