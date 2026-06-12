# Research: sources/gcc/gcc/testsuite/rust/compile/derive-debug1.rs

## Purpose
This file is a GCC Rust compile-suite regression for built-in derive macro expansion. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Sized`, `Debug`. Structs: `Formatter`, `Error`, `Foo`, `Bar`. Enums: `Result`, `Baz`. Type aliases: `Result`. Modules: `core`, `fmt`. Functions: `fmt`. Derived traits/macros: `Debug`. Feature gates: `no_core`, `lang_items`. Stub lang items: `sized`, `Ok`, `Err`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `struct Formatter; // { dg-warning "is never constructed" }`, `struct Error; // { dg-warning "is never constructed" }`, `// { dg-warning "stub implementation" "" { target *-*-* } .-1 }`, `struct Foo { a: i32, b: i64 } // { dg-warning "is never constructed" }`, and 1 more. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sized`, `Ok`, `Err`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: warning: is never constructed, warning: stub implementation.
