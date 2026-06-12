# Research: sources/gcc/gcc/testsuite/rust/execute/torture/derive_clone_enum1.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down derived `Clone` support for enum values. It declares crate-level attributes such as feature(no_core), no_core, feature(lang_items) to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on clone, main.

## Important APIs/data structures
- Enabled unstable features: no_core, lang_items.
- Language items provided locally: clone.
- Function definitions present in the file: clone, main.
- Traits declared here: Clone.
- Enum types shaping variants or control decisions: MixAndMatch.
- Derive annotations under test: Clone.
- `impl` surfaces exercised directly: Clone for i32.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 1 `if` site(s), 1 `for` site(s), 3 `match` site(s).
- Pattern selection is validated by arranging mutually exclusive arms where only the correct lowered branch yields the expected return value or output.
- Any `for` loop coverage depends on successful desugaring to iterator protocol calls, so the loop body is only the visible tip of a larger trait-based expansion.

## Dependencies
- Frontend dependencies include unstable features no_core, lang_items, which means the testcase is tied to compiler support for those gated capabilities.
- Derive-based files depend on compiler-synthesized trait implementations rather than handwritten impls.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the derived `Clone` support for enum values contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Derived-impl tests are sensitive to synthesis order and path resolution, so small compiler refactors can break them in ways handwritten impl coverage would miss.

## Test/build signals
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
