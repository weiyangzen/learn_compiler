# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/merge-1.c

## Purpose
Thin wrapper test that retargets a shared merge implementation to the VLS configuration and validates masked vector-merge code generation.

## Important APIs/Data Structures
- The file itself mainly contributes DejaGnu directives and include wiring; any executable surface is delegated through included sources or macro expansion.

## Control Flow
- After setting VLS-specific options, the file includes ../vls-vlmax/merge-1.c, so the operation bodies come from shared source while this wrapper provides target configuration and final checks.
- Validation ends with DejaGnu `dg-final` checks, notably assembler-times {\tvmerge.vvm} x11; assembler-not {\tvms}; assembler-times {\tvlm.v} x11.

## Dependencies
- Source-level dependencies: ../vls-vlmax/merge-1.c.
- Compile options hard-code the target contract: `-march=rv64gcv_zvfhmin -mabi=lp64d -O3 -mrvv-max-lmul=m8`.
- The file depends on GCC's DejaGnu testsuite harness understanding `dg-do`, `dg-options`, scan directives, and any helper directives such as `check-function-bodies`.

## Integration Points
- It integrates with the RISC-V RVV VLS autovectorization tests by instantiating fixed-length variants and asserting specific assembly or optimizer-dump outcomes.

## Risks
- The test is architecture- and option-sensitive: changes to RVV ISA strings, ABI, LMUL limits, or optimization flags can invalidate the expected output without any source-level semantic change.
- Because the wrapper includes another `.c` file, failures may actually originate in the shared implementation rather than in the wrapper's local directives.

## Test/Build Signals
- `dg-do compile` makes this a compile-only test; there is no runtime or linker validation in the file itself.
- Primary build signal: `-march=rv64gcv_zvfhmin -mabi=lp64d -O3 -mrvv-max-lmul=m8`.
- Key post-build checks: \tvmerge.vvm x11; \tvms; \tvlm.v x11.
