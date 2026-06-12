# Research: sources/gcc/gcc/testsuite/rust/compile/additional-trait-bounds2nr2.rs

## Purpose
This file is a GCC Rust compile-suite regression for trait-bound checking. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `A`. Feature gates: `no_core`, `optin_builtin_traits`, `lang_items`. Stub lang items: `sync`.

## Control flow
There is no runtime `main`; the file is checked through top-level declarations and expected diagnostics.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `impl dyn A + Send + Sync + NonExist {} // { dg-error "could not resolve type path .NonExist." }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sync`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: could not resolve type path .NonExist..
