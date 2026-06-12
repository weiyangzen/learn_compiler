# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/spill-less.c

## Purpose
This file is a GCC testsuite compile-only testcase named `spill-less.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile target loongarch64*-*-*` case through DejaGnu, and the file-local directives define the pass/fail condition. It is primarily a backend code-generation regression: the source creates a narrow pattern, and DejaGnu scans the assembly or dump artifacts to catch future lowering changes. The visible callable surface is convert. Scenario-shaping compiler options include -O3 -fno-strict-aliasing.

## Important APIs/data structures
- Function definitions in the file: convert.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 1 `return` site(s).
- Final validation is delegated to testsuite scans such as st\\.d, fld\\.d, movgr2fr\\.d, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are convert.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target loongarch64*-*-*` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O3 -fno-strict-aliasing.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially st\\.d, fld\\.d, movgr2fr\\.d, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate st\\.d, fld\\.d, movgr2fr\\.d while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile target loongarch64*-*-*`.
- In-source build options: -O3 -fno-strict-aliasing.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "st\\.d" } } */, /* { dg-final { scan-assembler-not "fld\\.d" } } */, /* { dg-final { scan-assembler "movgr2fr\\.d" } } */.
