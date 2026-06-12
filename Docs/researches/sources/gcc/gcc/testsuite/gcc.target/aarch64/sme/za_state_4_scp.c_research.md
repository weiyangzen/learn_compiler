# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_4_scp.c

## Purpose
This file is a thin stack-clash-protection wrapper around `za_state_4.c`. Its only job is to re-run the same ZA state-creation code-generation coverage with `-fstack-clash-protection` enabled so that SME prologue and TPIDR2 save/restore logic stay correct when stack probing is active.

## Important APIs/Data Structures
- The only source-level dependency is `#include "za_state_4.c"`, so all `__arm_new("za")` test bodies come from the included file.
- The local `dg-options` switch changes the backend environment to `-O -fno-optimize-sibling-calls -fstack-clash-protection` without changing the functional test corpus.

## Control Flow
There is no local runtime control flow. DejaGnu compiles this wrapper, preprocesses the included base file into the translation unit, and then reuses the original `check-function-bodies` expectations under a different prologue/epilogue pass.

## Dependencies
- Depends directly on `za_state_4.c` for every test body and asm regex.
- Depends on the DejaGnu harness to honor the altered `dg-options` line.

## Integration Points
Integration is with GCC's AArch64 SME backend after stack-clash instrumentation has been inserted. This catches regressions where probe generation would disturb ZA save buffers, `smstart`/`smstop`, or TPIDR2 bookkeeping.

## Risks
Because the wrapper has no independent logic, failures are diagnostic rather than local: they usually mean either the included base test changed shape or stack-clash prologue generation now interacts badly with SME state management. The file also inherits whatever coverage gaps exist in `za_state_4.c`.

## Test/Build Signals
- Includes: `za_state_4.c`.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fno-optimize-sibling-calls -fstack-clash-protection" }`.
