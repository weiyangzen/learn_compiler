# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/inline-atomics-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/inline-atomics-3.c` is a runtime `riscv/amo` testcase for RISC-V atomic memory-operation mapping across ISA extensions and memory models. It keeps the program small so execution can confirm the compiler-selected behavior directly rather than inferring correctness only from assembly scans.

## Important APIs/data structures
Defined functions: test_fetch_add, test_fetch_sub, test_fetch_and, test_fetch_nand, test_fetch_xor, test_fetch_or, test_add_fetch, test_sub_fetch, test_and_fetch, test_nand_fetch, test_xor_fetch, test_or_fetch, and 7 more. File-scope objects or declarations used as fixtures: count, res, init. Named structs/unions/enums: A. Attributes under test: packed. Builtins or special helper calls: __atomic_fetch_add, __atomic_fetch_sub, __atomic_fetch_and, __atomic_fetch_nand, __atomic_fetch_xor, __atomic_fetch_or, __atomic_add_fetch, __atomic_sub_fetch, __atomic_and_fetch, __atomic_nand_fetch, and 2 more.

## Control flow
The testcase executes real code after compilation. It usually prepares simple inputs, invokes one or more target-sensitive operations, and traps or aborts on mismatch. In source terms it contains 19 function definition(s), 1 loop(s), 108 conditional branch site(s), 1 `return` statement(s), and 109 abort-style failure path(s).

## Dependencies
Primary compiler flags: -minline-atomics -Wno-address-of-packed-member.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of packed. Builtin expansion is another integration surface for __atomic_fetch_add, __atomic_fetch_sub, __atomic_fetch_and, __atomic_fetch_nand, __atomic_fetch_xor, and 7 more. Runtime cases also integrate with startup and libc conventions through `main`, helper calls, and trap-style result validation.

## Risks
Attribute-driven cases can become fragile when target defaults or attribute merging rules evolve, because both acceptance and emitted code may shift together. Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached. Runtime coverage is narrow by design, so nearby miscompilations may survive if they preserve the specific checked output.

## Test/build signals
`dg-do` modes: run. Key option strings: -minline-atomics -Wno-address-of-packed-member.
