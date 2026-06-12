# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/narrow-gp-writes-2.c

## Purpose
This file exercises the AArch64 `narrow_gp_writes` RTL optimization pass. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 1 assembler expectation(s), 2 RTL-dump expectation(s) rather than reusable program output. The source defines `test_parallel_set`.

## Important APIs/data structures
Primary code-visible elements are defined functions `test_parallel_set`. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The file primarily defines `test_parallel_set` and lets the testsuite inspect the generated compiler output for those symbols. Calls among local helpers include `test_parallel_set`. The bodies contain 0 loop(s) and 1 conditional/switch site(s), which provide the backend with the shape it must optimize or lower. There is little or no standalone program orchestration beyond feeding the optimizer or instruction selector the intended pattern.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O2 -mnarrow-gp-writes -fdump-rtl-narrow_gp_writes.

## Integration points
The testcase integrates with the AArch64 backend, RTL pass behavior, final assembler emission. RTL dump checks bind the test to a named backend pass and make the pass's success/failure visible to the harness. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable. Named-pass RTL checks can become stale if the implementation moves to a different pass or uses a different success message.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -O2 -mnarrow-gp-writes -fdump-rtl-narrow_gp_writes. Post-build verification uses 1 assembler scan(s), 2 RTL-dump scan(s).
