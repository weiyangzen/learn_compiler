# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp_run-13.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp_run-13.c` is a runtime `riscv/rvv` testcase for partial-vector SLP formation, permutation shaping, and tail-safe execution. It validates the optimized program by executing small deterministic loops and checking postconditions directly.

## Important APIs/data structures
Defined functions: main. Attributes under test: optimize. Builtins or special helper calls: __builtin_abort. Local macros shaping the testcase: N1, N2, HARNESS.

## Control flow
The testcase executes real code after compilation. Typical flow is: initialize deterministic buffers or scalars, call the optimized helper under test, and compare results against explicit expectations or a golden loop. In source terms it contains 1 function definition(s), 2 loop(s), 2 conditional branch site(s), 0 `return` statement(s), and 1 abort/assert failure path(s).

## Dependencies
Direct includes: "slp-13.c". Conditional extra flags: -mrvv-vector-bits=scalable -fno-vect-cost-model. Local macros also shape the testcase: N1, N2, HARNESS.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. It also integrates with sibling tests through local includes such as "slp-13.c", which provide shared helpers, macro-generated functions, or runtime fixtures. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of optimize. Builtin expansion is another integration surface for __builtin_abort. Runtime cases also integrate with `main`, libc startup, and trap-style validation via `assert` or `__builtin_abort`.

## Risks
Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code. Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached. Runtime coverage is narrow by design, so nearby miscompilations may survive if they preserve the specific checked outputs.

## Test/build signals
`dg-do` modes: run. Additional harness gates: 1 directive(s).
