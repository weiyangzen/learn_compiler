# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/multiple_rgroup_zbb.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/multiple_rgroup_zbb.c` is a compile-only `riscv/rvv` regression that pins down multiple register-group partial-vector loops and grouped memory updates. The source body is intentionally small so dump or assembly scans can isolate one vectorizer/backend decision.

## Important APIs/data structures
Defined functions: test. Attributes under test: noipa.

## Control flow
The file contains 1 function definition(s), 1 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as vsetvli\tzero,\s*\[a-z0-9\]+,\s*e16,\s*m\[1248\],\s*ta,\s*ma, vsetvli\tzero,\s*\[a-z0-9\]+,\s*e32,\s*m\[1248\],\s*ta,\s*ma, vsetvli\tzero,\s*\[a-z0-9\]+,\s*e64,\s*m\[1248\],\s*ta,\s*ma, vsetivli\tzero,\s*\[0-9\]+,\s*e64,\s*m\[1248\],\s*ta,\s*ma.

## Dependencies
Direct includes: <stdint-gcc.h>. Primary compiler flags: -march=rv64gcv_zbb -mabi=lp64d -O2 -mrvv-vector-bits=zvl -fno-schedule-insns -fno-schedule-insns2.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of noipa. DejaGNU's post-compile scan stage is essential because emitted assembly or internal dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in scheduling, register allocation, or mnemonic spelling can fail the test without changing semantics. Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gcv_zbb -mabi=lp64d -O2 -mrvv-vector-bits=zvl -fno-schedule-insns -fno-schedule-insns2. `dg-final` assertions: 4 total. Representative scan patterns: vsetvli\tzero,\s*\[a-z0-9\]+,\s*e16,\s*m\[1248\],\s*ta,\s*ma, vsetvli\tzero,\s*\[a-z0-9\]+,\s*e32,\s*m\[1248\],\s*ta,\s*ma, vsetvli\tzero,\s*\[a-z0-9\]+,\s*e64,\s*m\[1248\],\s*ta,\s*ma, vsetivli\tzero,\s*\[0-9\]+,\s*e64,\s*m\[1248\],\s*ta,\s*ma.
