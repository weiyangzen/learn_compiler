# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/bmaskbshuf-2.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `run`.

## Important APIs/Data Structures
- Defined functions: `__attribute__`, `main`.
- Builtins/APIs under test: `__builtin_shuffle`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `noinline, noclone`, `vector_size(8`.

## Control Flow
- Control enters through `__attribute__`, `main` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `for` loops, `if` branches, inline assembly, a `main` harness, `abort`-based checks.

## Dependencies
- Primary DejaGnu action: `run`.
- Target/build options in this file: `dg-options "-mcpu=ultrasparc3 -O"`.
- Effective-target gating: `dg-require-effective-target ultrasparc_vis2_hw`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_shuffle`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- Runtime-oriented files also integrate with the target ABI and C runtime because success depends on actual execution, preserved values, or hardware state.

## Risks
- Run coverage is semantically stronger, but it is sensitive to target availability, OS support, and hardware feature gating.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do run`; `dg-options "-mcpu=ultrasparc3 -O"`; `dg-require-effective-target ultrasparc_vis2_hw`.
- There are no `dg-final` scan directives in this file, so the primary signal is whether compile/link/run succeeds under the requested target settings.
