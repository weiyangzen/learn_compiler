# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_5_scp.c

## Purpose
This file is the stack-clash-protection variant of `za_state_5.c`. It reruns the shared-ZA-state code-generation scenarios with `-fstack-clash-protection` enabled so GCC validates the `__arm_inout("za")` calling convention even after stack probing rewrites the frame setup.

## Important APIs/Data Structures
- `#include "za_state_5.c"` imports the full shared-state test corpus rather than redefining it here.
- The local `dg-options` line is the only behavior change, forcing the backend through the stack-clash-protection path.

## Control Flow
This wrapper contributes no new control flow. The preprocessor folds `za_state_5.c` into the translation unit, and the DejaGnu harness recompiles the same test functions under the new option set.

## Dependencies
- Hard dependency on `za_state_5.c` for functions, asm regex blocks, and SME state transitions.
- DejaGnu must respect the wrapper-local option line to make the configuration meaningful.

## Integration Points
The integration point is GCC's AArch64 prologue/epilogue generation after stack-clash probing. It specifically checks that shared ZA save/restore sequences and TPIDR2 traffic survive the probing pass.

## Risks
The wrapper cannot localize bugs by itself; any regression is observed through included code. It also does not add new semantic scenarios beyond what `za_state_5.c` already exercises, so untested call patterns remain untested here.

## Test/Build Signals
- Includes: `za_state_5.c`.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fno-optimize-sibling-calls -fstack-clash-protection" }`.
