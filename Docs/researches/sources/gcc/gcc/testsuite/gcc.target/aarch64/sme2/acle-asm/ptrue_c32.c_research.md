# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/ptrue_c32.c

## Purpose
Checks construction of all-true compact predicates for the file-specific element width and destination register class.

## Important APIs/Data Structures
Test harness macros: `TEST_PN`. ACLE APIs exercised: `svptrue_c32`. Assembly shapes under inspection: `ptrue`, `mov`.

## Control Flow
The file is declarative: 4 macro-instantiated wrappers are emitted from `TEST_PN` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. The wrappers only materialize compact predicate results, so control flow reduces to destination selection plus optional register-class moves for low-numbered predicate names.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svptrue_c32` must lower to `ptrue`, `mov` while still matching the generic overload spellings embedded beside the typed calls. Its main integration surface is compact predicate register-class handling between ACLE names and architectural PN/P registers.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Predicate tests are small but can regress if compact predicate register naming or move bridging rules change.

## Test/Build Signals
The file contains 4 wrapper tests; representative names include `ptrue_pn0`, `ptrue_pn7`, `ptrue_pn8`. Expected instructions seen in the regex bodies are `ptrue`, `mov`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
