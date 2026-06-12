# Research: sources/gcc/gcc/testsuite/rust/compile/macros/mbe/macro-issue3709-2.rs

## Purpose
- This file is a compile-only Rust testsuite case that targets declarative macro matching and expansion edge cases in the `macro_rules!` expander and matcher.
- It explicitly opts into unstable surface area with `no_core`, `lang_items`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The success condition is usually successful compilation of the reduced snippet, so the file serves as a non-crashing acceptance test for the targeted language path.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`, `lang_items`.
- Lang-item hooks are part of the testcase surface: `sized`, `copy`, `fn`, `fn_mut`, `fn_once`, `fn_once_output`.
- Important attributes visible to the front end include `inline`, `lang`, `unstable`, `must_use`, `stable`, `derive`.
- The file defines macros such as `impl_fn_for_zst`, making macro expansion itself part of the exercised API surface.
- The reduced program declares structs: `LinesAnyMap`.
- The reduced program declares traits: `Sized`, `Copy`, `Fn`, `FnMut`, `FnOnce`.
- The reduced program declares type-level items: `Output`.
- The reduced program declares functions: `call`, `call_mut`, `call_once`.

## Control Flow
- The file asks GCC Rust to stop after the `lowering` phase, so the interesting control path ends in an early front-end stage instead of full code generation.
- Control flow is intentionally shallow; helper functions such as `call`, `call_mut`, `call_once` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.
- `impl` blocks or trait implementations introduce a second semantic path where the compiler must resolve associated items, bounds, or receiver types before it can validate the testcase.
- For macro-focused files, control first moves through matcher parsing and expansion, then through the front-end stage that consumes the expanded tokens.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, `feature(lang_items)`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-additional-options "-frust-compile-until=lowering" }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is declarative macro matching and expansion edge cases, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.
- Declarative macro files sit on the handoff between matcher parsing and the normal parser that consumes expanded token trees, making them sensitive to both expansion and post-expansion parsing.

## Risks
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Macro regressions are prone to phase-order bugs: a fix in token matching, expansion hygiene, or post-expansion parsing can surface new behavior in other macro tests that share the same expander machinery.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-additional-options "-frust-compile-until=lowering" }`.
- No explicit `dg-error`/`dg-warning` expectations are present, so the file mainly guards against rejection, ICEs, or phase-specific crashes.
- The compile-until flag makes completion of `lowering` itself a build signal; later lowering or codegen phases are intentionally out of scope.
