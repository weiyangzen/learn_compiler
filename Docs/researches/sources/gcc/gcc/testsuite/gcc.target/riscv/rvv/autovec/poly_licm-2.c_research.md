# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/poly_licm-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/poly_licm-2.c` is a compile-only `riscv/rvv` regression that pins down poly-int aware LICM and RVV loop-invariant motion stability. The source body is intentionally small so dump or assembly scans can isolate one vectorizer/backend decision.

## Important APIs/data structures
Defined functions: AAA. Typedefs present: uint16_t.

## Control flow
The file contains 1 function definition(s), 2 loop(s), 0 branch site(s), and 0 `return` statement(s). The code shape is intentionally shallow so the targeted vectorizer or backend behavior remains easy to isolate.

## Dependencies
Primary compiler flags: -march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or internal dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in scheduling, register allocation, or mnemonic spelling can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2. `dg-final` assertions: 1 total.
