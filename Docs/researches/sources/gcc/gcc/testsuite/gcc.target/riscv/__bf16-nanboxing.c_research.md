# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/__bf16-nanboxing.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/__bf16-nanboxing.c` is a compile-only `riscv` regression that locks down RISC-V `__bf16` arithmetic, calling convention, or NaN-boxing behavior. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: test1, test2, test3, test. File-scope objects or declarations used as fixtures: gvar. Named structs/unions/enums: U.

## Control flow
The file contains 4 function definition(s), 0 loop(s), 0 branch site(s), and 4 `return` statement(s). Observable success is checked externally through scan patterns such as li\[ \t\], fmv\.w\.x\[ \t\].

## Dependencies
Primary compiler flags: -march=rv64ifd -mabi=lp64d -mcmodel=medlow -O.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64ifd -mabi=lp64d -mcmodel=medlow -O. `dg-final` assertions: 2 total. Representative scan patterns: li\[ \t\], fmv\.w\.x\[ \t\].
