# Research: sources/gcc/gcc/config/sparc/sparc-passes.def

## Purpose
This file injects SPARC-specific passes into GCC's target pass pipeline.

## Important APIs/Data Structures
- Single pass insertion directive: `INSERT_PASS_AFTER (pass_delay_slots, 1, pass_work_around_errata)`.

## Control Flow
At GCC build/configuration time, the pass manager generator reads this file and schedules `pass_work_around_errata` immediately after the first `pass_delay_slots` instance for SPARC targets.

## Dependencies
It depends on GCC's pass-definition DSL and on an implementation of `pass_work_around_errata`, declared via `make_pass_work_around_errata` in `sparc-protos.h`.

## Integration Points
This file is the handoff point between the generic GCC pass pipeline and SPARC-specific post-delay-slot erratum handling.

## Risks
Pass ordering is correctness-sensitive. Moving an erratum workaround earlier or later could break assumptions about delay-slot filling or final instruction shapes.

## Test/Build Signals
Build-time pass registration must succeed, and SPARC regression tests covering hardware errata or delay-slot-sensitive sequences are the main runtime signal that the pass sits in the right place.
