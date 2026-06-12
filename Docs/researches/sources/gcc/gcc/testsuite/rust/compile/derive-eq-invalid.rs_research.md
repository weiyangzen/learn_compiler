# Research: sources/gcc/gcc/testsuite/rust/compile/derive-eq-invalid.rs

## Purpose
This file is a GCC Rust compile-suite regression for built-in derive macro expansion. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `PartialEq`, `Eq`, `Sized`, `StructuralPartialEq`, `StructuralEq`. Structs: `PhantomData`, `NotEq`, `Container`. Modules: `core`, `cmp`. Functions: `eq`, `ne`, `assert_receiver_is_total_eq`. Derived traits/macros: `PartialEq`, `Eq`. Feature gates: `no_core`, `lang_items`. Stub lang items: `eq`, `phantom_data`, `sized`, `structural_peq`, `structural_teq`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `#[derive(Eq, PartialEq)] // { dg-error "bounds not satisfied for NotEq .Eq." }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `eq`, `phantom_data`, `sized`, `structural_peq`, `structural_teq`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: bounds not satisfied for NotEq .Eq..
