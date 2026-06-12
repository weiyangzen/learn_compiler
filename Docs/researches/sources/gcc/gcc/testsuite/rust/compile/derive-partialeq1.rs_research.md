# Research: sources/gcc/gcc/testsuite/rust/compile/derive-partialeq1.rs

## Purpose
This file is a GCC Rust compile-suite regression for built-in derive macro expansion. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Sized`, `Copy`, `StructuralPartialEq`, `PartialEq`. Structs: `Foo`, `Bar`, `Baz`. Functions: `eq`, `ne`, `puts`, `print`, `main`. Derived traits/macros: `PartialEq`, `Copy`. Feature gates: `no_core`, `intrinsics`, `lang_items`. Stub lang items: `sized`, `copy`, `structural_peq`, `eq`.

## Control flow
`main` calls `Bar`, `print`.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `#[derive(PartialEq, Copy)] // { dg-warning "unused name" }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sized`, `copy`, `structural_peq`, `eq`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: warning: unused name.
