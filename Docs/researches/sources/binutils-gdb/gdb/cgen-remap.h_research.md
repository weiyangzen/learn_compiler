# Research: sources/binutils-gdb/gdb/cgen-remap.h

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/cgen-remap.h`
- Purpose: preprocessor-only name remapping layer for CGEN-generated headers.
- Important symbols/configuration:
  - Requires `GDB_CGEN_REMAP_PREFIX` before inclusion.
  - Macro pipeline: `GDB_CGEN_REMAP_2` -> `_1` -> `GDB_CGEN_REMAP`.
  - Remaps a fixed set of CGEN identifiers (`cgen_operand_type`, `cgen_cpu_desc`, `CGEN_INSN_TABLE`, etc.) to prefixed names.
- Dependencies: pure macro header; no runtime dependencies.
- Integration role: prevents C++ ODR/name collisions when multiple CGEN-generated interfaces are included into GDB.
- Risks: only listed symbols are remapped; newly introduced CGEN names must be added manually or collisions remain.
- Study notes: the header is intentionally mechanical; correctness depends on include ordering and the caller defining the prefix first.
