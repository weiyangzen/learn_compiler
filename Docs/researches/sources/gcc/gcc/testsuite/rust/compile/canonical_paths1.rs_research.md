# Research: sources/gcc/gcc/testsuite/rust/compile/canonical_paths1.rs

## Purpose
This file is a GCC Rust compile-suite regression for canonical path resolution. It is primarily a code-generation or lowered-IR expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Traits: `Sized`, `TR`. Structs: `Foo`. Modules: `A`. Functions: `test`. Feature gates: `no_core`, `lang_items`. Stub lang items: `sized`.

## Control flow
No runtime driver is needed. The test is carried by top-level declarations and compiler diagnostics only.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `// { dg-additional-options "-w -fdump-tree-gimple -frust-crate=example" }`, `// { dg-final { scan-tree-dump-times {example::A::<impl example::Foo>::test} 2 gimple } }`, `// { dg-final { scan-tree-dump-times {example::A::<impl example::Foo as example::TR>::test} 1 gimple } }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: `sized`.

## Integration points
Besides basic parsing and type checking, this file integrates with GCC's dump-scanning infrastructure. The DejaGNU harness compiles the crate with the requested dump flags and then scans the resulting IR or assembly for the spelled pattern.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: scan-tree-dump `example::A::<impl example::Foo>::test` x2 in `gimple`, scan-tree-dump `example::A::<impl example::Foo as example::TR>::test` x1 in `gimple`. Custom compiler flags in the header comment are part of the test contract and can be as important as the Rust source itself.
