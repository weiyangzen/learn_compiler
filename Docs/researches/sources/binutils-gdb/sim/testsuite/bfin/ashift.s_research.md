# Research: sources/binutils-gdb/sim/testsuite/bfin/ashift.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/ashift.s`
Purpose: Exhaustive arithmetic-shift test generator for 16-bit values across wide signed shift ranges, with and without saturation. Key items: `ashift_test` macro, inputs `0x8001`, `0x4002`, `0x0001`, shift counts from `33` to `-34`, and `(S)` variants. Integration role: strong specification of 16-bit shift-count interpretation and saturation rules. Risks/study notes: one of the best reference files in this set for shift semantics.
