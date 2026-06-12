# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/div_s64.c

## Purpose
This file validates integer division lowering for `svdiv_s64_*` and scalar-divisor forms `svdiv_n_s64_*` on `svint64_t`. It is both a correctness and optimization test: beyond plain division, it checks backend strength reduction and special-case lowering using `sdiv/sdivr/neg/asrd` for constants like `-1`, `1`, `2`, `3`, and the file-specific boundary values such as MAXPOW = 1ULL<<62 and INT64_MIN edge cases.

## Important APIs/Data Structures
The key APIs are `svdiv_s64_*` and `svdiv_n_s64_*`, exercised through `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. The vector result type is `svint64_t`, scalar divisors are passed as `int64_t` or compile-time constants, and the file-level `MAXPOW` macro encodes one of the optimization thresholds that the backend should recognize.

## Control Flow
The file is arranged by predication form: merge-mode tests first, then zeroing-mode tests, then `x` tests. Within each form it covers vector/vector division, scalar-divisor division, and a series of constant divisors. For untied zeroing and `x` cases, the regex often allows either a direct divide or the corresponding reverse-divide instruction, because commuting operands can be a legitimate backend choice.

## Dependencies
The only include is `test_sve_acle.h`, plus the file-local `#define MAXPOW ...` constant and the final `check-function-bodies` directive. No extra architecture flags are needed.

## Integration Points
This file touches GCC's constant-folding and strength-reduction logic, the AArch64 SVE divide instruction selector, predication lowering, and scalar-to-vector move insertion. It is particularly valuable as a regression guard for the interaction between middle-end simplification and backend pattern recognition.

## Risks
Integer division has several brittle edges: signedness must remain correct, special constants must keep their optimized form, and the backend must not lose track of predication when rewriting division into negation, arithmetic shift, logical shift, or select-like sequences. The edge cases around large powers of two and minimum integer values are especially likely to expose regressions.

## Test/Build Signals
The final signal is the body matcher. These files provide strong diagnostic value because a failure usually identifies exactly which constant or predication mode stopped using the expected specialized code sequence.

