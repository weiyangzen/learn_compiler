# Research: sources/gcc/gcc/testsuite/rust/compile/issue-4148.rs

## Purpose
- This file preserves a previously reported bug fix by reducing the behavior to one focused regression around a regression testcase pinned to a previously reported GCC Rust issue.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 7 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- The reduced program declares functions: `ret_parens`, `arg_ret_parens`, `ret_rpit_parens2`, `ret_parens3`.

## Control Flow
- Control flow is intentionally shallow; helper functions such as `ret_parens`, `arg_ret_parens`, `ret_rpit_parens2`, `ret_parens3` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-warning "unnecessary parentheses around block return value" "#4148" { xfail *-*-* } .+1 }`; `// { dg-warning "unnecessary parentheses around type" "#4148" { xfail *-*-* } .+1 }`; `// { dg-warning "unnecessary parentheses around pattern" "#4148" { xfail *-*-* } .+1 }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is a regression testcase pinned to a previously reported GCC Rust issue, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-warning "unnecessary parentheses around block return value" "#4148" { xfail *-*-* } .+1 }`; `// { dg-warning "unnecessary parentheses around type" "#4148" { xfail *-*-* } .+1 }`; `// { dg-warning "unnecessary parentheses around pattern" "#4148" { xfail *-*-* } .+1 }`.
- Expected diagnostic density is `dg-warning=7`.
