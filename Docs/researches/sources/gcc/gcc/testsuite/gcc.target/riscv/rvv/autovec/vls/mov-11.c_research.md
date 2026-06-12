# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/mov-11.c

## Purpose
Direct code-generation test for vector move/load-store lowering, checking concrete function bodies for 39 fixed-width move helpers.

## Important APIs/Data Structures
- Concrete helper functions present in the source: mov0, asm, asm, mov1, asm, asm, mov2, asm, asm, mov3, asm, asm ....

## Control Flow
- Each concrete helper is structurally simple: it loads a fixed-size vector object, optionally binds it to a temporary, and stores the result back so GCC can lower the operation into RVV instructions.
- Validation is driven by DejaGnu directives in comments rather than runtime execution.

## Dependencies
- Source-level dependencies: def.h.
- Compile options hard-code the target contract: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -mrvv-max-lmul=m8 -O3 -fno-schedule-insns -fno-schedule-insns2`.
- The file depends on GCC's DejaGnu testsuite harness understanding `dg-do`, `dg-options`, scan directives, and any helper directives such as `check-function-bodies`.

## Integration Points
- It integrates with the RISC-V RVV VLS autovectorization tests by instantiating fixed-length variants and asserting specific assembly or optimizer-dump outcomes.
- `check-function-bodies` binds the file to the testsuite's regex-based body verifier, making exact per-function assembly shape part of the contract.

## Risks
- The test is architecture- and option-sensitive: changes to RVV ISA strings, ABI, LMUL limits, or optimization flags can invalidate the expected output without any source-level semantic change.
- Function-body regex checks are sensitive to harmless scheduling or register-allocation differences, which explains why several move tests disable scheduling.

## Test/Build Signals
- `dg-do compile` makes this a compile-only test; there is no runtime or linker validation in the file itself.
- Primary build signal: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -mrvv-max-lmul=m8 -O3 -fno-schedule-insns -fno-schedule-insns2`.
