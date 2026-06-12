# Research: sources/gcc/gcc/testsuite/rust/compile/cttz_nonzero.rs

## Purpose
This file is a GCC Rust compile-suite regression for intrinsic lowering for count-trailing-zeroes. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Sized`, `Copy`. Functions: `cttz_nonzero`, `main`. Feature gates: `intrinsics`, `lang_items`, `no_core`. Stub lang items: `sized`, `copy`.

## Control flow
`main` calls `cttz_nonzero` and uses `unsafe`.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `// { dg-do compile }`, `pub fn cttz_nonzero<T>(x: T) -> u32; // { dg-error "cttz intrinsics can only be used with basic integer types .got 'bool'." }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sized`, `copy`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: cttz intrinsics can only be used with basic integer types .got 'bool'..
