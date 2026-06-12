# Research: sources/gcc/gcc/testsuite/rust/compile/bad_as_bool_char.rs

## Purpose
This file is a GCC Rust compile-suite regression for rejection of invalid syntax or typing. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Functions: `main`. Feature gates: `no_core`.

## Control flow
The `main` body is intentionally minimal; it exists only to force the front end to type-check the declarations in a complete crate.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `let fone = t as f32; // { dg-error "casting .bool. as .f32. is invalid" }`, `let fzero = f as f64; // { dg-error "casting .bool. as .f64. is invalid" }`, `let nb = 0u8 as bool; // { dg-error "cannot cast .u8. as .bool." }`, `let nc = true as char; // { dg-error "cannot cast .bool. as .char., only .u8. can be cast as .char." }`, and 3 more. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: casting .bool. as .f32. is invalid, error: casting .bool. as .f64. is invalid, error: cannot cast .u8. as .bool., error: cannot cast .bool. as .char., only .u8. can be cast as .char., error: casting .char. as .f32. is invalid, error: cannot cast .char. as .bool., error: cannot cast .u32. as .char., only .u8. can be cast as .char..
