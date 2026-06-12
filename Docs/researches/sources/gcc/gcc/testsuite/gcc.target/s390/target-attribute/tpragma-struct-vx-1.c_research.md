# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tpragma-struct-vx-1.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `tpragma-struct-vx-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute`. DejaGNU drives it as a `run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down how `#pragma GCC target` toggles vector-enabled structure layout and member offsets on s390. The scenario is shaped by compiler options such as -march=z900 -mno-vx -mzarch. The visible callable surface is foo, bar, main.

## Important APIs/data structures
- Function definitions in the file: foo, bar, main.
- Data-structure surface: typedefs c.
- Local macro definitions shaping semantics: V16.
- GCC attributes used as part of the contract: vector_size, noinline.
- Per-function target strings exercised directly in source: arch=z13,vx, arch=z13,no-vx.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_offsetof, __builtin_memcpy.

## Control flow
- The runtime path calls two differently attributed helpers, records the computed member offset, copies vector bytes out of a local struct, and accumulates a small numeric return code on mismatch.
- Raw source flow-shaping constructs include 4 `if` condition(s), 1 `return` site(s).
- Stateful pragma scopes or option stacks appear through arch=z13,vx, arch=z13,no-vx.
- Named entry points participating directly in this flow are foo, bar, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements target_attribute, s390_vx.
- In-source compiler-option dependencies: -march=z900 -mno-vx -mzarch.
- Local macro definitions that shape the testcase: V16.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size, noinline.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Builtins like __builtin_offsetof, __builtin_memcpy connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- Attribute handling is part of the integration surface through vector_size, noinline.

## Risks
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.
- These tests are brittle against deliberate formatting changes in the emitted `-mdebug` option notes even when semantic option precedence remains correct.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -march=z900 -mno-vx -mzarch.
- Effective-target gating: target_attribute, s390_vx.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
