# Research: sources/binutils-gdb/include/cgen/basic-modes.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/cgen/basic-modes.h`
- Purpose and integration: portable CGEN integer mode typedefs. It maps mode names (`QI`, `HI`, `SI`, `DI`, plus unsigned forms) onto `<stdint.h>` fixed-width types so generated opcode/semantics code can use machine-independent names.
- Important symbols and risks: `MAKEDI(hi, lo)` constructs a 64-bit `DI` from 32-bit halves with sign extension on `hi`. The header is simple, but it assumes `int64_t`/`uint64_t` exist and that callers understand the signed cast behavior in `MAKEDI`.
