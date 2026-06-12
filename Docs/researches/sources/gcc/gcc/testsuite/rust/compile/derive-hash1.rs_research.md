# Research: sources/gcc/gcc/testsuite/rust/compile/derive-hash1.rs

## Purpose
This file is a GCC Rust compile-suite regression for built-in derive macro expansion. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Sized`, `DiscriminantKind`, `Hasher`, `Hash`. Structs: `Foo`, `Bar`. Enums: `Baz`. Type aliases: `Discriminant`. Functions: `discriminant_value`, `hash`, `hash_slice`. Derived traits/macros: `Hash`. Feature gates: `no_core`, `intrinsics`, `lang_items`. Stub lang items: `sized`, `discriminant_kind`, `discriminant_type`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `struct Foo { // { dg-warning "never constructed" }`, `struct Bar(i32, i64); // { dg-warning "never constructed" }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sized`, `discriminant_kind`, `discriminant_type`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: warning: never constructed.
