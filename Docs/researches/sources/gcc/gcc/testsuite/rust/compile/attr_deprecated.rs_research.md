# Research: sources/gcc/gcc/testsuite/rust/compile/attr_deprecated.rs

## Purpose
This file is a GCC Rust compile-suite regression for attribute parsing and lowering. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Functions: `test1`, `test`, `test2`, `main`. Feature gates: `no_core`.

## Control flow
`main` calls `test`, `test1`, `test2`.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `test(); // { dg-warning ".attr_deprecated::test. is deprecated" }`, `test1(); // { dg-warning ".attr_deprecated::test1. is deprecated: do not use this function" }`, `test2(); // { dg-warning ".attr_deprecated::test2. is deprecated: a different message" }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: warning: .attr_deprecated::test. is deprecated, warning: .attr_deprecated::test1. is deprecated: do not use this function, warning: .attr_deprecated::test2. is deprecated: a different message.
