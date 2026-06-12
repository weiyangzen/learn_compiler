# Research: sources/gcc/gcc/testsuite/rust/execute/torture/derive-partialeq2.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down derived `PartialEq` code generation and comparison semantics. It declares crate-level attributes such as feature(no_core), no_core, feature(intrinsics, lang_items) to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on eq, ne, puts, print, main. It also relies on local modules like core, intrinsics.

## Important APIs/data structures
- Enabled unstable features: no_core, intrinsics, lang_items.
- Language items provided locally: discriminant_kind, discriminant_type, sized, copy, structural_peq, eq.
- Function definitions present in the file: eq, ne, puts, print, main.
- External ABI entry points referenced directly: puts [C].
- Traits declared here: DiscriminantKind, Sized, Copy, StructuralPartialEq, PartialEq.
- Enum types shaping variants or control decisions: Foo.
- Module structure visible in the file: core, intrinsics.
- Derive annotations under test: PartialEq.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 1 `if` site(s), 2 `unsafe` site(s).
- Observable output is produced through C-ABI printing calls, which turns code-generation correctness into a concrete runtime transcript.

## Dependencies
- Frontend dependencies include unstable features no_core, intrinsics, lang_items, which means the testcase is tied to compiler support for those gated capabilities.
- It depends on local module wiring for core, intrinsics.
- It also depends on a C runtime surface being linkable for the referenced extern functions.
- Rust intrinsic declarations are a direct dependency, so the backend must recognize the intrinsic ABI and lower each call correctly.
- Derive-based files depend on compiler-synthesized trait implementations rather than handwritten impls.
- DejaGNU directives embedded in comments further constrain the environment: // { dg-output "true\r*\nfalse\r*\nfalse\r*\nfalse\r*\nfalse\r*\n" }.
- NUL-terminated string literals show that the test is prepared to cross a raw C ABI boundary without `std` helpers.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- Embedded harness directives define integration behavior such as runtime output checks or extra compiler flags: // { dg-output "true\r*\nfalse\r*\nfalse\r*\nfalse\r*\nfalse\r*\n" }.
- Any extern block integrates the testcase with the platform C ABI, usually for output or for checking symbol naming and variadic-call lowering.
- Intrinsic-based tests integrate directly with compiler-known operations instead of ordinary library shims, so failures usually point at lowering rather than user code.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the derived `PartialEq` code generation and comparison semantics contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Unsafe pointer casts or C ABI calls make the scenario sensitive to layout, calling convention, and code-generation details that may vary by target.
- Intrinsic coverage is brittle around backend-specific semantics such as zero handling, sign interpretation, or integer-width selection.
- Derived-impl tests are sensitive to synthesis order and path resolution, so small compiler refactors can break them in ways handwritten impl coverage would miss.

## Test/build signals
- Runtime stdout is part of the pass condition, with expected transcript fragments such as true\r*\nfalse\r*\nfalse\r*\nfalse\r*\nfalse\r*\n.
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
- C-library output calls provide a secondary build/run signal by making the chosen control-flow path externally visible.
