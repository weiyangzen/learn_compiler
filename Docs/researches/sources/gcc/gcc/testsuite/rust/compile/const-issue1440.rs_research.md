# Research: sources/gcc/gcc/testsuite/rust/compile/const-issue1440.rs

## Purpose
This file is a GCC Rust compile-suite regression for const item and const evaluation handling. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Sized`. Modules: `intrinsics`, `mem`. Functions: `wrapping_add`, `rotate_left`, `rotate_right`, `offset`, `transmute`, `size_of`, `to_le`. Feature gates: `no_core`, `intrinsics`, `lang_items`. Stub lang items: `sized`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `// { dg-additional-options "-w" }`, `// { dg-error "only functions marked as .const. are allowed to be called from constant contexts" "" { target *-*-* } .-1 }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sized`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: only functions marked as .const. are allowed to be called from constant contexts. Custom compiler flags in the header comment are part of the test contract and can be as important as the Rust source itself.
