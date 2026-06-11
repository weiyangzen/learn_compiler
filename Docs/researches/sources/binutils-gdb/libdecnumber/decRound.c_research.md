# Research: sources/binutils-gdb/libdecnumber/decRound.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decRound.c`
- Purpose: small internal rounding-mode bridge used for decimal-float testing/support in libgcc.
- Important symbols/configuration: keeps static global `__dfp_rounding_mode`; `__dfp_set_round` maps `FE_DEC_*` integer modes to `enum rounding`; `__dfp_get_round` performs reverse mapping; `__decGetRound` exposes the current decNumber rounding mode.
- Dependencies/integration: depends on `decContext.h` for rounding enum values and `decRound.h` for declarations/macros.
- Risks/study notes: process-global mutable state is not thread-local; unsupported modes silently fall back to half-even on set, but return `-1` on impossible internal state during get.
