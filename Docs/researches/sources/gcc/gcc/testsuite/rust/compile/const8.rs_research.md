# Research: sources/gcc/gcc/testsuite/rust/compile/const8.rs

## Purpose
This file is a GCC Rust compile-suite regression for const item and const evaluation handling. It is primarily a code-generation or lowered-IR expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Structs: `Foo`, `Bar`, `Baz`. Functions: `main`. Feature gates: `no_core`.

## Control flow
The `main` body is intentionally minimal; it exists only to force the front end to type-check the declarations in a complete crate.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `// { dg-options "-w -O0 -fdump-tree-gimple" }`, `// { dg-final { scan-tree-dump-times {d = 2.0} 1 gimple } }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
Besides basic parsing and type checking, this file integrates with GCC's dump-scanning infrastructure. The DejaGNU harness compiles the crate with the requested dump flags and then scans the resulting IR or assembly for the spelled pattern.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: scan-tree-dump `d = 2.0` x1 in `gimple`.
