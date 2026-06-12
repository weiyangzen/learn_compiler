# Research: sources/gcc/gcc/testsuite/rust/execute/torture/cttz_nonzero.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down the nonzero trailing-zero intrinsic contract where zero is outside the intended domain. It declares crate-level attributes such as feature(no_core), no_core, feature(intrinsics), feature(lang_items) to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on abort, main.

## Important APIs/data structures
- Enabled unstable features: no_core, intrinsics, lang_items.
- Language items provided locally: sized.
- Function definitions present in the file: abort, main.
- External ABI entry points referenced directly: abort [rust-intrinsic].
- Traits declared here: Sized.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 16 `if` site(s), 1 `unsafe` site(s).
- Failure is often expressed by calling an intrinsic `abort`, so each predicate in the file acts like an assertion against the compiler-generated behavior.

## Dependencies
- Frontend dependencies include unstable features no_core, intrinsics, lang_items, which means the testcase is tied to compiler support for those gated capabilities.
- It also depends on a C runtime surface being linkable for the referenced extern functions.
- Rust intrinsic declarations are a direct dependency, so the backend must recognize the intrinsic ABI and lower each call correctly.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- Intrinsic-based tests integrate directly with compiler-known operations instead of ordinary library shims, so failures usually point at lowering rather than user code.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the the nonzero trailing-zero intrinsic contract where zero is outside the intended domain contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Unsafe pointer casts or C ABI calls make the scenario sensitive to layout, calling convention, and code-generation details that may vary by target.
- Intrinsic coverage is brittle around backend-specific semantics such as zero handling, sign interpretation, or integer-width selection.

## Test/build signals
- Any unexpected value path aborts immediately, so successful execution requires every checked predicate to hold.
