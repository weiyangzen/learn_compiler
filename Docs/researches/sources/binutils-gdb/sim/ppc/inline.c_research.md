# Research: sources/binutils-gdb/sim/ppc/inline.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/inline.c`
- Purpose: translation unit that conditionally `#include`s many simulator `.c` files to realize the project’s inline-module strategy.
- Important symbols: sequence of `#if (... & INCLUDE_MODULE) #include "foo.c"` blocks for bits, endian, icache, core, vm, model, device, semantics, idecode, etc.
- Dependencies: `defs.h`, `std-config.h`, and `inline.h`; compile-time inline policy macros like `BITS_INLINE`, `CORE_INLINE`.
- Integration role: provides one place where “inlined” module implementations are materialized, enabling static/inline cross-module compilation strategies.
- Risks/study notes: build behavior depends strongly on preprocessor configuration; debugging symbol ownership and ODR-like issues are harder because `.c` files are textually included.
