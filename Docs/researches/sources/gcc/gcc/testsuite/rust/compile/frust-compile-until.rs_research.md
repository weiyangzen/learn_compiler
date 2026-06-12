# Research: sources/gcc/gcc/testsuite/rust/compile/frust-compile-until.rs

## Purpose
- This file is a narrow Rust front-end testcase for unstable feature gating and attribute recognition.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The success condition is usually successful compilation of the reduced snippet, so the file serves as a non-crashing acceptance test for the targeted language path.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- The reduced program declares functions: `foo`, `main`.

## Control Flow
- The file asks GCC Rust to stop after the `unsafety` phase, so the interesting control path ends in an early front-end stage instead of full code generation.
- Execution-oriented structure is usually minimal: `main()` or a similarly small driver creates one reduced expression path that forces the targeted parse, expansion, or type-check decision.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-additional-options "-frust-compile-until=unsafety" }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is unstable feature gating and attribute recognition, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-additional-options "-frust-compile-until=unsafety" }`.
- No explicit `dg-error`/`dg-warning` expectations are present, so the file mainly guards against rejection, ICEs, or phase-specific crashes.
- The compile-until flag makes completion of `unsafety` itself a build signal; later lowering or codegen phases are intentionally out of scope.
