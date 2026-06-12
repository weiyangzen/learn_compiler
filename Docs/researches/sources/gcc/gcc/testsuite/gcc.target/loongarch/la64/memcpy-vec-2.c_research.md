# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/memcpy-vec-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `memcpy-vec-2.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is test. Scenario-shaping compiler options include -O2 -mabi=lp64d -march=la464 -mno-strict-align.

## Important APIs/data structures
- Function definitions in the file: test.
- User-declared data structures and type aliases: typedefs vec.
- Target-specific builtin or intrinsic entry points: __builtin_memcpy.
- GCC attributes used as part of the contract: vector_size (32), aligned (32.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Final validation is delegated to testsuite scans such as xvst, \tvst, st\\.d|stptr\\.d, st\\.w|stptr\\.w, st\\.h, st\\.b, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -mabi=lp64d -march=la464 -mno-strict-align.
- Attribute parsing or semantics depend on GCC understanding: vector_size (32), aligned (32.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially xvst, \tvst, st\\.d|stptr\\.d, st\\.w|stptr\\.w, st\\.h, st\\.b, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_memcpy integrate front-end declarations with target-specific builtin expansion in the backend.
- GCC attribute or pragma processing is part of the contract via vector_size (32), aligned (32, so both parser and target-option plumbing are exercised.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate xvst, \tvst, st\\.d|stptr\\.d, st\\.w|stptr\\.w, and 2 more while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -mabi=lp64d -march=la464 -mno-strict-align.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "xvst" 2 } } */, /* { dg-final { scan-assembler-times "\tvst" 1 } } */, /* { dg-final { scan-assembler-times "st\\.d|stptr\\.d" 1 } } */, /* { dg-final { scan-assembler-times "st\\.w|stptr\\.w" 1 } } */, /* { dg-final { scan-assembler-times "st\\.h" 1 } } */, /* { dg-final { scan-assembler-times "st\\.b" 1 } } */.
