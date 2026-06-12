# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/inline-atomics-6.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/inline-atomics-6.c` is a runtime `riscv/amo` testcase for RISC-V atomic memory-operation mapping across ISA extensions and memory models. It keeps the program small so execution can confirm the compiler-selected behavior directly rather than inferring correctness only from assembly scans.

## Important APIs/data structures
Defined functions: main. File-scope objects or declarations used as fixtures: v, expected, max, desired, zero. Builtins or special helper calls: __atomic_compare_exchange_n, __atomic_compare_exchange. Local macros controlling the testcase: STRONG, WEAK.

## Control flow
The testcase executes real code after compilation. It usually prepares simple inputs, invokes one or more target-sensitive operations, and traps or aborts on mismatch. In source terms it contains 1 function definition(s), 0 loop(s), 24 conditional branch site(s), 1 `return` statement(s), and 25 abort-style failure path(s).

## Dependencies
Primary compiler flags: -minline-atomics. Local macros also shape the testcase: STRONG, WEAK.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. Builtin expansion is another integration surface for __atomic_compare_exchange_n, __atomic_compare_exchange. Runtime cases also integrate with startup and libc conventions through `main`, helper calls, and trap-style result validation.

## Risks
Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached. Runtime coverage is narrow by design, so nearby miscompilations may survive if they preserve the specific checked output.

## Test/build signals
`dg-do` modes: run. Key option strings: -minline-atomics.
