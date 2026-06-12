# Research: sources/gcc/gcc/testsuite/rust/compile/issue-1981.rs

## Purpose
- This file preserves a previously reported bug fix by reducing the behavior to one focused regression around a regression testcase pinned to a previously reported GCC Rust issue.
- It explicitly opts into unstable surface area with `no_core`, `intrinsics`, `lang_items`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The success condition is usually successful compilation of the reduced snippet, so the file serves as a non-crashing acceptance test for the targeted language path.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`, `intrinsics`, `lang_items`.
- Lang-item hooks are part of the testcase surface: `sized`, `const_ptr`, `mut_ptr`.
- Important attributes visible to the front end include `lang`.
- The reduced program declares structs: `Block`, `UnalignedBlock`.
- The reduced program declares traits: `Sized`, `Step`.
- The reduced program declares functions: `offset`, `copy_nonoverlapping`, `move_val_init`, `uninit`, `swap_nonoverlapping`, `swap_nonoverlapping_one`, `write`, `read`, and 8 more.
- The reduced program declares modules: `intrinsics`, `ptr`, `mem`.

## Control Flow
- Execution-oriented structure is usually minimal: `main()` or a similarly small driver creates one reduced expression path that forces the targeted parse, expansion, or type-check decision.
- `impl` blocks or trait implementations introduce a second semantic path where the compiler must resolve associated items, bounds, or receiver types before it can validate the testcase.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, `feature(intrinsics)`, `feature(lang_items)`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- Direct module dependencies include `intrinsics`, `ptr`, `mem`. External `mod foo;` entries also make sibling fixture files part of the compile graph.
- The file relies on default compile-test harness behavior, so compiler exit status and the absence of internal errors are the main external dependencies.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is a regression testcase pinned to a previously reported GCC Rust issue, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.
- Module declarations make integration cross file boundaries, so the test can exercise crate loading, sibling source discovery, or item visibility across compilation units.

## Risks
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- This testcase relies on default compile-test behavior, so a clean front-end pass without crashes or unexpected diagnostics is the main success signal.
- No explicit `dg-error`/`dg-warning` expectations are present, so the file mainly guards against rejection, ICEs, or phase-specific crashes.
