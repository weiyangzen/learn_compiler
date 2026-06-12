# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-ld1r-compile.c

## Purpose
- replicated load formation (`ld1r`) coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics. Most loop bodies are supplied by an included template and specialized through local macros.

## Important APIs/Data Structures
- Assembler patterns/oracles: ld1r\\t\{v\[0-9\]+\.8b; ld1r\\t\{v\[0-9\]+\.16b; ld1r\\t\{v\[0-9\]+\.4h; ld1r\\t\{v\[0-9\]+\.8h; ld1r\\t\{v\[0-9\]+\.4s.
- Template include parameters are provided through preprocessor symbols before including the `.x` helper file.

## Control Flow
- A local macro prelude configures a shared `.x` template; the included template contributes the actual loop bodies.

## Dependencies
- Direct includes: stdint.h, vect-ld1r.x.
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O3 -fno-tree-loop-distribute-patterns -fno-vect-cost-model".
- Target feature gating is explicit via `#pragma GCC target`: +nosve.

## Integration Points
- The file is a specialization layer over a shared `.x` template, so changes here affect only macro configuration while loop bodies live in the included helper.
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Behavior is split between this file and an external template include, so regressions may originate outside the visible file body.
- Feature gating assumes a non-SVE code path; target-default changes could invalidate the intended backend path.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O3 -fno-tree-loop-distribute-patterns -fno-vect-cost-model".
- Assembler/body expectations: `ld1r\\t\{v\[0-9\]+\.8b`; `ld1r\\t\{v\[0-9\]+\.16b`; `ld1r\\t\{v\[0-9\]+\.4h`; `ld1r\\t\{v\[0-9\]+\.8h`; `ld1r\\t\{v\[0-9\]+\.4s`; `ldr\\t\x\[0-9\]+`.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
