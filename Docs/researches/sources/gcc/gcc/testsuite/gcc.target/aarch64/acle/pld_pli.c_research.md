# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/pld_pli.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__pldx, __pld, __pli, __plix`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__pldx`, `__pld`, `__pli`, `__plix`. Top-level wrappers/helpers: `prefetch_for_read_write(void *a)`, `prefetch_simple(void *a)`, `prefetch_instructions(void *a)`. Notable macro scaffolding: `PLD`, `PST`, `L1`, `L2`, `L3`, `SLC`, `KEEP`, `STRM`.

## Control Flow
Execution is case-by-case through `prefetch_for_read_write`, `prefetch_simple`, `prefetch_instructions`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-march=armv8-a -O2" }`; `{ dg-final { check-function-bodies "**" "" "" } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
