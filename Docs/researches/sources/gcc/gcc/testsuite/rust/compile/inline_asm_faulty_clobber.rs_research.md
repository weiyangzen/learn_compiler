# Research: sources/gcc/gcc/testsuite/rust/compile/inline_asm_faulty_clobber.rs

## Purpose
- This file is a narrow Rust front-end testcase for inline assembly parsing, operand validation, option checking, and safety gating.
- It explicitly opts into unstable surface area with `no_core`, `rustc_attrs`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 3 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`, `rustc_attrs`.
- Important attributes visible to the front end include `rustc_builtin_macro`.
- The file defines macros such as `asm`, making macro expansion itself part of the exercised API surface.
- The reduced program declares functions: `main`.

## Control Flow
- Execution-oriented structure is usually minimal: `main()` or a similarly small driver creates one reduced expression path that forces the targeted parse, expansion, or type-check decision.
- For inline-assembly cases, the control path is dominated by macro parsing: operand lists, options, and safety context are validated before normal expression typing continues.
- For macro-focused files, control first moves through matcher parsing and expansion, then through the front-end stage that consumes the expanded tokens.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, `feature(rustc_attrs)`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `asm!("nop", clobber_abi()); // { dg-error "at least one abi must be provided as an argument to 'clobber_abi'" }`; `asm!("nop", clobber_abi+); // { dg-error "expected '\\(', found '\\+'" }`; `asm!("nop", clobber_abi); // { dg-error "expected '\\(', found end of macro arguments" }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is inline assembly parsing, operand validation, option checking, and safety gating, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Macro regressions are prone to phase-order bugs: a fix in token matching, expansion hygiene, or post-expansion parsing can surface new behavior in other macro tests that share the same expander machinery.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `asm!("nop", clobber_abi()); // { dg-error "at least one abi must be provided as an argument to 'clobber_abi'" }`; `asm!("nop", clobber_abi+); // { dg-error "expected '\\(', found '\\+'" }`; `asm!("nop", clobber_abi); // { dg-error "expected '\\(', found end of macro arguments" }`.
- Expected diagnostic density is `dg-error=3`.
