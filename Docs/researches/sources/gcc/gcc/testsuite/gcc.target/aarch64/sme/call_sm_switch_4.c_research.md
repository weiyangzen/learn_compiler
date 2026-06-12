# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_4.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`.
- Data structures: `struct callbacks`.
- Attribute surface: `streaming`, `streaming_compatible`, `aarch64_vector_pcs`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- DejaGNU integration: `// { dg-final { scan-assembler-not {[dpqz][0-9]+,} } }`, `// { dg-final { scan-assembler-not {smstart\tsm} } }`, `// { dg-final { scan-assembler-not {smstop\tsm} } }`.
- External call surface: `ns_callee`, `s_callee`, `sc_callee`, `__attribute__`, `ns_ptr`, `sc_ptr`, `s_ptr`.
- Backend/runtime hooks under test: `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls" }`.
- Assembly checks: 3 DejaGNU scan or body-check directive(s) validate the generated output.
