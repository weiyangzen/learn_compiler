# Research: sources/gcc/gcc/testsuite/rust/compile/macros/proc/attribute_crate_type.rs

## Purpose
- This file is a parser/diagnostic regression for builtin, declarative, or proc-macro front-end integration at the proc-macro-facing attribute boundary.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 1 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- Important attributes visible to the front end include `proc_macro_attribute`.
- The reduced program declares functions: `my_invalid_macro`.

## Control Flow
- Control flow is intentionally shallow; helper functions such as `my_invalid_macro` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-additional-options "-frust-crate-type=lib" }`; `#[proc_macro_attribute] // { dg-error "the .#.proc_macro_attribute.. attribute is only usable with crates of the .proc-macro. crate type" }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is builtin, declarative, or proc-macro front-end integration, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Macro regressions are prone to phase-order bugs: a fix in token matching, expansion hygiene, or post-expansion parsing can surface new behavior in other macro tests that share the same expander machinery.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-additional-options "-frust-crate-type=lib" }`; `#[proc_macro_attribute] // { dg-error "the .#.proc_macro_attribute.. attribute is only usable with crates of the .proc-macro. crate type" }`.
- Expected diagnostic density is `dg-error=1`.
