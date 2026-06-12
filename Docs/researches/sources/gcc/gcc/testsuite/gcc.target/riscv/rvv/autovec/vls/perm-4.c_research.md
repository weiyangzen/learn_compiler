# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/perm-4.c

## Purpose
Compile-only RVV permutation test that exercises vector rearrangement patterns and checks the emitted permute-related instructions.

## Important APIs/Data Structures
- The file itself mainly contributes DejaGnu directives and include wiring; any executable surface is delegated through included sources or macro expansion.

## Control Flow
- After setting VLS-specific options, the file includes ../vls-vlmax/perm-4.c, so the operation bodies come from shared source while this wrapper provides target configuration and final checks.
- Validation ends with DejaGnu `dg-final` checks, notably assembler-times {vrgather\.vv\tv[0-9]+,\s*v[0-9]+,\s*v[0-9]+} x19; assembler-times {vrgatherei16\.vv\tv[0-9]+,\s*v[0-9]+,\s*v[0-9]+} x12; assembler-times {vrsub\.vi} x24; assembler-times {vrsub\.vx} x7.

## Dependencies
- Source-level dependencies: ../vls-vlmax/perm-4.c.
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
- Key post-build checks: vrgather\.vv\tv[0-9]+,\s*v[0-9]+,\s*v[0-9]+ x19; vrgatherei16\.vv\tv[0-9]+,\s*v[0-9]+,\s*v[0-9]+ x12; vrsub\.vi x24; vrsub\.vx x7.
