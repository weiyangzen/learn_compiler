# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/struct_vect_24_run.c

## Purpose
- This runtime harness executes the implementation imported from `struct_vect_24.c` on real SVE hardware and checks scalar-equivalent results lane by lane.
- It exists to turn a code-shape testcase into a semantic regression test, so the same transformation is checked both by compilation and by actual execution.

## Important APIs/Data Structures
- Primary functions/macros generated in this file include `__attribute__`.
- Macro-generated coverage is driven by `TEST_LOOP`, which expands the same source idea across multiple data widths, types, or operand variants.
- Compiler builtins referenced explicitly: `__builtin_abort`.

## Control Flow
- `main` initializes deterministic inputs, invokes the functions imported from `struct_vect_24.c`, and recomputes expected results with scalar logic before aborting on any mismatch.
- The execution path therefore combines compile-time vectorization of the included implementation with runtime semantic checking on an SVE-capable target.

## Dependencies
- Compilation options encoded in the testcase: `-O3 -fopenmp-simd -fstack-clash-protection --param stack-clash-protection-guard-size=16`.
- Header/source dependencies visible in the file: `struct_vect_24.c`.
- Effective-target gating is explicit: `{ dg-require-effective-target supports_stack_clash_protection }`.
- DejaGNU mode selection comes from `{ dg-do run { target aarch64_sve_hw } }`, which determines whether the test is compile-only, assemble-only, or runtime hardware-gated.

## Integration Points
- The file integrates directly with `struct_vect_24.c` via `#include`, so the runtime harness and compile testcase share exactly the same generated functions and macros.
- It is the semantic sidecar for an assembly-oriented testcase: the paired compile file proves code shape, while this harness proves the transformed loop still computes the right values.

## Risks
- Runtime coverage is bounded by the chosen array sizes and sample values, so unusual corner cases can still escape if they are not represented in the harness data.
- Because execution requires the effective target named in the `dg-do run` directive, this file can be skipped on systems without matching SVE hardware support.
- Direct inclusion of another source file means behavior can change through edits in the included file even when this wrapper itself is untouched.

## Test/Build Signals
- The observable pass signal is compile or run success under the encoded DejaGNU directives, with no additional textual scan beyond the default exit status.
