# Research: sources/gcc/gcc/testsuite/rust/execute/torture/partial-ord-3.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down manual `PartialOrd` semantics and relational operator lowering. It declares crate-level attributes such as feature(no_core), no_core, feature(intrinsics, lang_items) to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on eq, ne, assert_receiver_is_total_eq, partial_cmp, lt, le, and 9 more. It also relies on local modules like core, option, marker, cmp, intrinsics.

## Important APIs/data structures
- Enabled unstable features: no_core, intrinsics, lang_items, clamp.
- Language items provided locally: None, Some, phantom_data, structural_peq, structural_teq, sized, eq, partial_ord, discriminant_kind, discriminant_type.
- Function definitions present in the file: eq, ne, assert_receiver_is_total_eq, partial_cmp, lt, le, gt, ge, cmp, max, min, clamp, and 3 more.
- External ABI entry points referenced directly: puts [C].
- Traits declared here: StructuralPartialEq, StructuralEq, Sized, PartialEq, Eq, PartialOrd, Ord, DiscriminantKind.
- Struct types shaping state or fixtures: PhantomData, Foo.
- Enum types shaping variants or control decisions: Option, Ordering.
- Module structure visible in the file: core, option, marker, cmp, intrinsics.
- Derive annotations under test: PartialEq, Eq, Clone, Copy, Debug, Hash.
- `impl` surfaces exercised directly: PartialEq for isize, PartialOrd for isize, PartialEq for i32, Eq for i32, PartialOrd for i32, Ord for i32, PartialEq for Foo, Eq for Foo, PartialOrd for Foo, Ord for Foo.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 12 `if` site(s), 10 `for` site(s), 5 `match` site(s), 1 `unsafe` site(s).
- Observable output is produced through C-ABI printing calls, which turns code-generation correctness into a concrete runtime transcript.
- Pattern selection is validated by arranging mutually exclusive arms where only the correct lowered branch yields the expected return value or output.
- Any `for` loop coverage depends on successful desugaring to iterator protocol calls, so the loop body is only the visible tip of a larger trait-based expansion.

## Dependencies
- Frontend dependencies include unstable features no_core, intrinsics, lang_items, clamp, which means the testcase is tied to compiler support for those gated capabilities.
- It depends on local module wiring for core, option, marker, cmp, intrinsics.
- It also depends on a C runtime surface being linkable for the referenced extern functions.
- Rust intrinsic declarations are a direct dependency, so the backend must recognize the intrinsic ABI and lower each call correctly.
- Derive-based files depend on compiler-synthesized trait implementations rather than handwritten impls.
- DejaGNU directives embedded in comments further constrain the environment: /* { dg-output "x == y\r*\nx > z\r*\nx < z\r*\nx >= y\r*\nx <= y\r*\n" } */, /* { dg-options "-w" } */.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- Embedded harness directives define integration behavior such as runtime output checks or extra compiler flags: /* { dg-output "x == y\r*\nx > z\r*\nx < z\r*\nx >= y\r*\nx <= y\r*\n" } */, /* { dg-options "-w" } */.
- Any extern block integrates the testcase with the platform C ABI, usually for output or for checking symbol naming and variadic-call lowering.
- Intrinsic-based tests integrate directly with compiler-known operations instead of ordinary library shims, so failures usually point at lowering rather than user code.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the manual `PartialOrd` semantics and relational operator lowering contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Unsafe pointer casts or C ABI calls make the scenario sensitive to layout, calling convention, and code-generation details that may vary by target.
- Intrinsic coverage is brittle around backend-specific semantics such as zero handling, sign interpretation, or integer-width selection.
- Derived-impl tests are sensitive to synthesis order and path resolution, so small compiler refactors can break them in ways handwritten impl coverage would miss.

## Test/build signals
- Runtime stdout is part of the pass condition, with expected transcript fragments such as x == y\r*\nx > z\r*\nx < z\r*\nx >= y\r*\nx <= y\r*\n.
- The testcase requests extra compiler options -w, which are part of reproducing the intended behavior.
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
- C-library output calls provide a secondary build/run signal by making the chosen control-flow path externally visible.
