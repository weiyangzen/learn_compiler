# Research: sources/binutils-gdb/sim/ppc/igen.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/igen.h`
- Purpose: shared declarations/constants for the generator and generated-code emission logic.
- Important symbols: `igen_code` bitmask enum for calls vs jumps, icache, direct access, semantic duplication; function signature macros (`ICACHE_FUNCTION_FORMAL`, `SEMANTIC_FUNCTION_FORMAL`); extern globals controlling generation.
- Dependencies: used across `igen.c` and generator backend files.
- Integration role: establishes the generator’s configuration ABI and the template-dependent function prototype strings used while writing C code.
- Risks/study notes: many “string macro” signatures depend on the mutable global `code`, so output shape is globally stateful rather than explicitly parameterized.
