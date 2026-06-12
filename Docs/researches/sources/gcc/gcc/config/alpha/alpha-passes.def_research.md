# Research: sources/gcc/gcc/config/alpha/alpha-passes.def

## Purpose
Registers Alpha-specific RTL passes into GCC's pass pipeline.

## Important APIs/Data Structures
Uses `INSERT_PASS_AFTER (pass_convert_to_eh_region_ranges, 1, pass_handle_trap_shadows)` and `INSERT_PASS_BEFORE (pass_shorten_branches, 1, pass_align_insns)`.

## Control Flow
This file is declarative pass-pipeline wiring. It tells GCC where Alpha's custom passes should run relative to generic passes.

## Dependencies
Depends on pass instances named `pass_handle_trap_shadows` and `pass_align_insns`, which are declared in `alpha-protos.h` and implemented elsewhere in the Alpha backend.

## Integration Points
Integrates Alpha-specific code-quality/correctness passes into the shared GCC optimization pipeline. Placement matters because one pass handles trap-shadow issues and the other aligns instructions before branch shortening.

## Risks
Pipeline order is the main risk. If generic pass names or assumptions change, these insertions can become invalid or semantically wrong even though the file is tiny.

## Test/Build Signals
Signals come from successful pass-manager construction and Alpha regression tests that would reveal misordered trap-shadow handling or alignment behavior.
