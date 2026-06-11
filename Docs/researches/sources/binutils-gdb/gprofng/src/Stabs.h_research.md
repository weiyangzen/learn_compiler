# Research: sources/binutils-gdb/gprofng/src/Stabs.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/Stabs.h`
- Purpose: declares the public interface for `Stabs` and the helper `Include` stack used while reconstructing source/include nesting from stabs or DWARF.
- Important symbols/config: `cpf_instr_type_t` defines analyzer instruction categories; `Stab_status` is the main error/status enum; `Stabs` exposes archive reading, source-line reading, symbol reading, PC/function lookup, offset-to-address mapping, and DWARF handoff.
- Dependencies/integration: depends on `dbe_structs.h`, `vec.h`, forward declarations for `Elf`, `Dwarf`, `Module`, `LoadObject`, `Function`, `Symbol`, `SourceFile`, and generic `Map`; header defines the contract consumed by the rest of gprofng’s binary/debug readers.
- Risks/study notes: ownership is manual and implicit (`char *path`, `char *lo_name`, vectors of raw pointers); `analyzerInfoMap` and `stabsModules` indicate cross-pass statefulness, so call order matters.
