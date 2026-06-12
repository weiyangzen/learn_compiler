# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_6.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `sve`, `svbool_t`.
- Data structures: `struct callbacks`.
- Attribute surface: `streaming`, `streaming_compatible`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.

## Dependencies
- Includes: `arm_sve.h`.
- Target toggles: `#pragma GCC target "+sve"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.
- The testcase also leans on SVE or NEON type definitions to stress interactions between SME mode switching and other vector ABIs.

## Integration Points
- DejaGNU integration: `// { dg-final { scan-assembler-not {[dpqz][0-9]+,} } }`, `// { dg-final { scan-assembler-not {smstart\tsm} } }`, `// { dg-final { scan-assembler-not {smstop\tsm} } }`.
- External call surface: `ns_callee`, `s_callee`, `sc_callee`, `ns_ptr`, `sc_ptr`, `s_ptr`.
- Backend/runtime hooks under test: `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls" }`.
- Assembly checks: 3 DejaGNU scan or body-check directive(s) validate the generated output.
