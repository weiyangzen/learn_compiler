# Research: sources/gcc/gcc/testsuite/rust/execute/torture/derive-default1.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down derived `Default` synthesis against a custom minimal core. It declares crate-level attributes such as feature(no_core), no_core, feature(lang_items) to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on default, main. It also relies on local modules like core, default.

## Important APIs/data structures
- Enabled unstable features: no_core, lang_items.
- Language items provided locally: sized.
- Function definitions present in the file: default, main.
- Traits declared here: Sized, Default.
- Struct types shaping state or fixtures: Foo, Bar.
- Module structure visible in the file: core, default.
- Derive annotations under test: Default.
- `impl` surfaces exercised directly: Default for i32.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 1 `for` site(s).
- Any `for` loop coverage depends on successful desugaring to iterator protocol calls, so the loop body is only the visible tip of a larger trait-based expansion.

## Dependencies
- Frontend dependencies include unstable features no_core, lang_items, which means the testcase is tied to compiler support for those gated capabilities.
- It depends on local module wiring for core, default.
- Derive-based files depend on compiler-synthesized trait implementations rather than handwritten impls.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the derived `Default` synthesis against a custom minimal core contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Derived-impl tests are sensitive to synthesis order and path resolution, so small compiler refactors can break them in ways handwritten impl coverage would miss.

## Test/build signals
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
