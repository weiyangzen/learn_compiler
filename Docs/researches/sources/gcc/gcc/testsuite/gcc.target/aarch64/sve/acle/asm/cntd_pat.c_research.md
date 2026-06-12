# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cntd_pat.c

## Purpose
This file validates pattern-sensitive scalable-length queries using `svcntd_pat` for `doubleword` counts. The goal is to prove that pattern enumerators are preserved far enough through lowering and optimization to produce specialized count, increment, decrement, and vector-arithmetic code instead of generic scalar materialization.

## Important APIs/Data Structures
The core APIs are `svcntd_pat` and the pattern enumerators `SV_POW2, SV_VL1..SV_VL256, SV_MUL3, SV_MUL4, SV_ALL`. The file mixes `PROTO` scalar helpers with vector add/sub tests that consume the pattern-derived count as an immediate-like scalar broadcast into vector operations.

## Control Flow
The file begins with direct count queries for individual patterns, then tests scalar accumulator updates for 32-bit and 64-bit values, and finally checks vector add/sub expressions that embed the count into element operations. Some small patterns are expected to fold to plain `mov`, `add`, or `sub`, while larger or semantic patterns should stay as `cnt*`/`inc*`/`dec*` forms. In other words, the control flow covers scalar count materialization, scalar increment/decrement, and vector add/sub using the pattern-derived count.

## Dependencies
The source depends on `test_sve_acle.h` and the file-level `check-function-bodies` directive. It relies on the standard SVE test configuration and does not add separate architecture flags.

## Integration Points
This file exercises GCC's mapping from ACLE pattern enums to AArch64 pattern operands. It also touches scalar-immediate folding, scalar-to-vector materialization, and pattern-aware instruction selection in the backend.

## Risks
Pattern handling is easy to regress because many cases sit on immediacy boundaries. If an enum starts lowering as a plain constant too early, the test may lose the intended `cnt* pat`, `inc*`, or `dec*` instruction. The vector add/sub cases also depend on consistent scalar-to-vector move selection.

## Test/Build Signals
As with the neighboring count tests, the only explicit signal is `check-function-bodies`. The regex comments are informative because they distinguish patterns expected to become literal constants from patterns expected to remain explicit SVE count forms.

