# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zabha-all-amo-ops-short-run.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zabha-all-amo-ops-short-run.c` is a runtime `riscv/amo` testcase for RISC-V atomic memory-operation mapping across ISA extensions and memory models. It keeps the program small so execution can confirm the compiler-selected behavior directly rather than inferring correctness only from assembly scans.

## Important APIs/data structures
The source is intentionally tiny; its effective interface is the test entrypoint plus the dg directives that define how GCC must compile it.

## Control flow
The testcase executes real code after compilation. It usually prepares simple inputs, invokes one or more target-sensitive operations, and traps or aborts on mismatch. In source terms it contains 0 function definition(s), 0 loop(s), 0 conditional branch site(s), 0 `return` statement(s), and 0 abort-style failure path(s).

## Dependencies
Direct includes: "inline-atomics-4.c". Primary compiler flags: -Wno-address-of-packed-member.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. It also integrates with sibling tests through local headers such as "inline-atomics-4.c", which provide shared declarations or helper fixtures. Runtime cases also integrate with startup and libc conventions through `main`, helper calls, and trap-style result validation.

## Risks
Runtime coverage is narrow by design, so nearby miscompilations may survive if they preserve the specific checked output.

## Test/build signals
`dg-do` modes: run. Key option strings: -Wno-address-of-packed-member.
