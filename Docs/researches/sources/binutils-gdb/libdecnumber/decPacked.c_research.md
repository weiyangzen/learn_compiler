# Research: sources/binutils-gdb/libdecnumber/decPacked.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decPacked.c`
- Purpose: converts between `decNumber` and classic packed-decimal BCD byte arrays with trailing sign nibble.
- Important symbols/configuration: `decPackedFromNumber` emits right-aligned packed digits and writes scale as `-exponent`; `decPackedToNumber` parses packed digits back into `decNumber`; uses `DECPPLUS/DECPMINUS` and alternates from `decPacked.h`.
- Dependencies/integration: depends on `decNumber.h`, `decPacked.h`, and `decNumberLocal.h`; uses `DECPOWERS`, `DECDPUN`, `decNumberZero`, and decNumber bit conventions.
- Risks/study notes: only finite values are supported; special values or oversized coefficients return `NULL`; `decPackedToNumber` validates sign placement and digit nibbles, and resets result to zero on failure; optimized divide-by-10 path only applies when `DECDPUN<=4`.
