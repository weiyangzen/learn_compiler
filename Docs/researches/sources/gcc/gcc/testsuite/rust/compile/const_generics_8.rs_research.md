# Research: sources/gcc/gcc/testsuite/rust/compile/const_generics_8.rs

## Purpose
This file is a GCC Rust compile-suite regression for const-generic parsing, defaults, and validation. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Sized`, `Fooable`. Structs: `Bidule`. Enums: `Bidoule`. Unions: `Bidoulepe`. Type aliases: `Bipboupe`. Functions: `const_default`. Feature gates: `no_core`, `lang_items`. Stub lang items: `sized`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `fn const_default<const N: i32 = 15>() {} // { dg-error "default values for const generic parameters are not allowed here" }`, `// { dg-error "default values for const generic parameters are not allowed here" "" {target *-*-* } .-1 }`, `// { dg-error "unconstrained type parameter" "" {target *-*-* } .-2 }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sized`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: default values for const generic parameters are not allowed here, error: unconstrained type parameter.
