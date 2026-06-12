# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/mov-zero-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `mov-zero-2.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is primarily a backend code-generation regression: the source creates a narrow pattern, and DejaGnu scans the assembly or dump artifacts to catch future lowering changes. The visible callable surface is get_double_zero, get_float_zero. Scenario-shaping compiler options include -O2 -mno-lsx.

## Important APIs/data structures
- Function definitions in the file: get_double_zero, get_float_zero.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is delegated to testsuite scans such as movgr2fr, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are get_double_zero, get_float_zero.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -mno-lsx.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially movgr2fr, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate movgr2fr while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -mno-lsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "movgr2fr" 2 } } */.
