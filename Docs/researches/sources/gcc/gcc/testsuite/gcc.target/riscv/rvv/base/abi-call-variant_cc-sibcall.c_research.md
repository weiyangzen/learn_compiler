# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-variant_cc-sibcall.c

## Purpose
This compile-only file tests when sibling-call optimization is allowed or suppressed across normal and vector calling-convention boundaries.

## Important APIs/Data Structures
The interesting functions are `f_try_sibcall_n2n`, `f_try_sibcall_n2v`, `f_try_sibcall_v2n`, and `f_try_sibcall_v2v`, paired with external declarations that are either plain or `riscv_vector_cc`.

## Control Flow
Each wrapper makes exactly one outbound call. The test then inspects whether GCC emitted `tail` or `call` and whether the wrapper symbol itself carries `.variant_cc`.

## Dependencies
It depends on RVV-enabled target options and DejaGnu `scan-assembler-times` checks for `.variant_cc`, `tail`, and `call`.

## Integration Points
This exercises the optimizer/backend interface: sibling-call conversion must respect the vector ABI’s caller-saved versus callee-saved vector register contract.

## Risks
The key regression would be allowing a vector-to-normal sibling call that skips preserving vector callee-saved state, but the inverse risk is over-conservative suppression that needlessly blocks valid tail calls.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv -mabi=lp64d -O2"  post-compile checks: scan-assembler-times "\\.variant_cc\tf_ext_n2n\n" 0; scan-assembler-times "\\.variant_cc\tf_ext_v2n\n" 0; scan-assembler-times "\\.variant_cc\tf_ext_n2v\n" 1; scan-assembler-times "\\.variant_cc\tf_ext_v2v\n" 1; ...
