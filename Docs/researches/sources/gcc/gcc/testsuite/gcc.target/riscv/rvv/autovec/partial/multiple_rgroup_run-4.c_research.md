# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/multiple_rgroup_run-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/multiple_rgroup_run-4.c` is a runtime `riscv/rvv` testcase for multiple register-group partial-vector loops and grouped memory updates. It validates the optimized program by executing small deterministic loops and checking postconditions directly.

## Important APIs/data structures
Defined functions: main. Attributes under test: optimize.

## Control flow
The testcase executes real code after compilation. Typical flow is: initialize deterministic buffers or scalars, call the optimized helper under test, and compare results against explicit expectations or a golden loop. In source terms it contains 1 function definition(s), 0 loop(s), 0 conditional branch site(s), 1 `return` statement(s), and 0 abort/assert failure path(s).

## Dependencies
Direct includes: "multiple_rgroup-4.c". Conditional extra flags: -mrvv-vector-bits=zvl.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. It also integrates with sibling tests through local includes such as "multiple_rgroup-4.c", which provide shared helpers, macro-generated functions, or runtime fixtures. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of optimize. Runtime cases also integrate with `main`, libc startup, and trap-style validation via `assert` or `__builtin_abort`.

## Risks
Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code. Runtime coverage is narrow by design, so nearby miscompilations may survive if they preserve the specific checked outputs.

## Test/build signals
`dg-do` modes: run. Additional harness gates: 1 directive(s).
