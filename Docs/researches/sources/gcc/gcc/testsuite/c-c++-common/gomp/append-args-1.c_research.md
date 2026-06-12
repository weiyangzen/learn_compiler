# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/append-args-1.c

## Purpose
This file tests openmp declare-variant dispatch rewriting with append_args, interop objects, and optional adjust_args/device mapping. The main constructs visible in the source are `declare variant repl0`, `declare variant repl1`, `declare variant repl2`, `declare variant repl3`. Representative harness expectations include `error: argument 1 of 'repl0' must be of 'omp_interop_t'`; `error: argument 1 of 'float repl0\\(short int, short int\\)' must be of 'omp_interop_t'`. The source focuses on how `dispatch` selects or rewrites calls to variant entry points.

## Important APIs/Data Structures
- OpenMP constructs under test: `declare variant repl0`, `declare variant repl1`, `declare variant repl2`, `declare variant repl3`, `declare variant repl4`, `declare variant repl5`, `declare variant repl6`, `dispatch`.
- Declared types/data carriers: `typedef enum omp_interop_t __GOMP_UINTPTR_T_ENUM`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There are 5 `dispatch` site(s), so call rewriting and variant selection are part of the effective control flow.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Variant-dispatch cases additionally depend on the declare-variant matcher, interop handling, and argument-rewriting hooks.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.
- `dispatch` coverage ties front-end resolution to variant metadata and interop object construction/destruction rules.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `argument 1 of 'repl0' must be of 'omp_interop_t'`, `argument 1 of 'float repl0\\(short int, short int\\)' must be of 'omp_interop_t'`, `'append_args' specified here`.
- Dispatch/variant tests are sensitive to argument ordering, implicit interop object synthesis, and device-pointer adjustment, so small front-end changes can miswire calls without obvious parser errors.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `12` error markers, `0` warning markers, `6` notes, `0` messages, `0` bogus checks, `0` final dump checks.
