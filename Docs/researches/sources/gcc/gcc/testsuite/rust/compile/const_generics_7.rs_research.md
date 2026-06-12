# Research: sources/gcc/gcc/testsuite/rust/compile/const_generics_7.rs

## Purpose
This file is a GCC Rust compile-suite regression for const-generic parsing, defaults, and validation. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Fooable`, `Traitable`. Structs: `S`, `Foo2`. Enums: `Foo3`. Unions: `Foo4`. Type aliases: `Foo`. Functions: `foo`. Feature gates: `no_core`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `pub fn foo<const N: FooBar>() {} // { dg-error "could not resolve" }`, `type Foo<const N: FooBar> = S<N>; // { dg-error "could not resolve" }`, `struct Foo2<const N: FooBar>; // { dg-error "could not resolve" }`, `enum Foo3<const N: FooBar> { // { dg-error "could not resolve" }`, and 3 more. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: could not resolve.
