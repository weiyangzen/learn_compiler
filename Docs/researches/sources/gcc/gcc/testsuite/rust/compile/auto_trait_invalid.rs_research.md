# Research: sources/gcc/gcc/testsuite/rust/compile/auto_trait_invalid.rs

## Purpose
This file is a GCC Rust compile-suite regression for auto trait restrictions. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Invalid`. Type aliases: `Foo`. Functions: `foo`, `bar`. Feature gates: `auto_traits`, `no_core`, `optin_builtin_traits`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `// { dg-error "auto traits cannot have methods or associated items" "" { target *-*-* } .-1 }`, `fn foo(); // { dg-message "remove this item" }`, `fn bar() {} // { dg-message "remove this item" }`, `type Foo; // { dg-message "remove this item" }`, and 2 more. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: auto traits cannot have methods or associated items, message: remove this item.
