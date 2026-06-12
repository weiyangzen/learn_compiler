# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/direct-move-long2.c

## Purpose
This file is a GCC testsuite runtime testcase named `direct-move-long2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `run target lp64` case, and the embedded directives define what counts as success. It checks register-to-register and memory-to-register moves across GPR, FPR, AltiVec, and VSX classes, with pass/fail driven by both functional copying and the absence or presence of direct-move opcodes. Scenario-shaping compiler options include -mdejagnu-cpu=power8 -O2.

## Important APIs/data structures
- The file intentionally exposes very little API surface; its contract is mostly the declaration syntax and embedded DejaGnu directives.

## Control flow
- Execution flows through `main` or small runtime helpers, prepares representative inputs, and uses `abort` or `__builtin_abort` to turn mismatches into hard test failures.

## Dependencies
- DejaGnu action and target gating come from `dg-do run target lp64` with effective-target requirements p8vector_hw.
- In-source compiler-option dependencies: -mdejagnu-cpu=power8 -O2.
- Conditional skip or expected-failure filters: { powerpc*-*-darwin*.
- Source-level include dependencies: "direct-move.h".
- Local macro definitions that shape the testcase: TYPE, IS_INT, NO_ALTIVEC, DO_MAIN, VSX_REG_ATTR.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Direct-move tests also integrate inline assembly constraints with GCC register allocation, because the artificial `asm` operands force values through particular register classes before the copy is validated.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed values or loops, not the full numeric, aliasing, or ABI surface of the targeted feature.

## Test/build signals
- Primary harness mode: `dg-do run target lp64`.
- In-source build options: -mdejagnu-cpu=power8 -O2.
- Effective-target gating: p8vector_hw.
- The main success signal is successful compilation, assembly, linking, or execution under the requested target/options, with little extra post-processing in the harness.
