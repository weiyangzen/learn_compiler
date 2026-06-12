# Research: sources/gcc/gcc/testsuite/rust/compile/feature.rs

## Purpose
- This file is a narrow Rust front-end testcase for unstable feature gating and attribute recognition.
- It explicitly opts into unstable surface area with `no_core`, `AA`, `iamcrabby`, `nonexistent_gccrs_feature`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 4 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`, `AA`, `iamcrabby`, `nonexistent_gccrs_feature`.
- The reduced program declares functions: `main`.

## Control Flow
- Execution-oriented structure is usually minimal: `main()` or a similarly small driver creates one reduced expression path that forces the targeted parse, expansion, or type-check decision.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `#![feature(AA)] //{ dg-error "unknown feature .AA." }`; `#![feature(iamcrabby)] // { dg-error "unknown feature .iamcrabby." }`; `#![feature(nonexistent_gccrs_feature)] // { dg-error "unknown feature .nonexistent_gccrs_feature." }`; `#![feature] // { dg-error "malformed .feature. attribute input" }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is unstable feature gating and attribute recognition, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `#![feature(AA)] //{ dg-error "unknown feature .AA." }`; `#![feature(iamcrabby)] // { dg-error "unknown feature .iamcrabby." }`; `#![feature(nonexistent_gccrs_feature)] // { dg-error "unknown feature .nonexistent_gccrs_feature." }`; `#![feature] // { dg-error "malformed .feature. attribute input" }`.
- Expected diagnostic density is `dg-error=4`.
