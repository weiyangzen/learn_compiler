# Research: sources/gcc/gcc/testsuite/rust/compile/diagnostic_underline.rs

## Purpose
- This file is a narrow Rust front-end testcase for unstable feature gating and attribute recognition.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 1 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- The reduced program declares statics/constants: `fn`.
- The reduced program declares functions: `barbarbar`, `foo`.

## Control Flow
- Control flow is intentionally shallow; helper functions such as `barbarbar`, `foo` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-additional-options "-quiet" }`; `/* { dg-options "-fdiagnostics-show-caret" } */`; `barbarbar();// { dg-error "only functions marked as 'const' are allowed to be called from constant contexts" }`; `/* { dg-begin-multiline-output "" }`; ... .

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is unstable feature gating and attribute recognition, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Multiline caret-output expectations are especially fragile: any change to underline width, line wrapping, or location accounting can flip the test even if the compiler still reports the same root error.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-additional-options "-quiet" }`; `/* { dg-options "-fdiagnostics-show-caret" } */`; `barbarbar();// { dg-error "only functions marked as 'const' are allowed to be called from constant contexts" }`; `/* { dg-begin-multiline-output "" }`; `{ dg-end-multiline-output "" } */`.
- Expected diagnostic density is `dg-error=1`.
