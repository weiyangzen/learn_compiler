# Research: sources/gcc/gcc/testsuite/rust/compile/all-cast.rs

## Purpose
This file is a GCC Rust compile-suite regression for cast typing and lowering. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Functions: `main`. Feature gates: `no_core`.

## Control flow
The `main` body is intentionally minimal; it exists only to force the front end to type-check the declarations in a complete crate.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `let x_is_nonzero = x as bool; // { dg-error "cannot cast .<integer>. as .bool." }`, `0u32 as char; // { dg-error "cannot cast .u32. as .char., only .u8. can be cast as .char." }`, `let x = &[1_usize, 2] as [usize]; // { dg-error "cast to unsized type: .& .usize; 2.. as ..usize.." }`, `let y: u32 = a as u32; // { dg-error "casting .& u8. as .u32. is invalid" }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: cannot cast .<integer>. as .bool., error: cannot cast .u32. as .char., only .u8. can be cast as .char., error: cast to unsized type: .& .usize; 2.. as ..usize.., error: casting .& u8. as .u32. is invalid.
