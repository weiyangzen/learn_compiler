# Research: sources/gcc/gcc/testsuite/rust/compile/box_syntax_feature_gate.rs

## Purpose
This file is a GCC Rust compile-suite regression for box syntax parsing and feature gating. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Structs: `Box`. Functions: `main`. Feature gates: `no_core`, `lang_items`. Stub lang items: `owned_box`.

## Control flow
The `main` body is intentionally minimal; it exists only to force the front end to type-check the declarations in a complete crate.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `// { dg-options "-frust-compile-until=lowering" }`, `let x: Box<_> = box 1; //{ dg-error "box expression syntax is experimental." "" { target *-*-* } }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `owned_box`.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: box expression syntax is experimental..
