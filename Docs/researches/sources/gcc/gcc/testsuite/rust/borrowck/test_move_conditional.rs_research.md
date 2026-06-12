# Research: sources/gcc/gcc/testsuite/rust/borrowck/test_move_conditional.rs

## Purpose
This file is a GCC Rust borrow-check regression for use-after-move diagnostics. It is compiled only through the borrow-checking stage and uses inline DejaGNU diagnostics to lock down the expected acceptance or rejection points.

## Important APIs/data structures
Structs: `A`. Functions: `test_move_conditional`, `test_move_fixed`. Feature gates in use: `no_core`.

## Control flow
The file encodes its scenarios as separate functions such as `test_move_conditional`, `test_move_fixed`. Each function creates a precise ownership or lifetime pattern and then places the expected error on the use site that should fail.

## Dependencies
The test depends on the Rust front end honoring `-frust-compile-until=compilation -frust-borrowcheck` plus caret and line-number diagnostics. Feature scaffolding: `no_core`. Lang-item scaffolding: none.

## Integration points
It lives under `testsuite/rust/borrowck`, so its direct integration point is the borrow-checker diagnostic pipeline rather than code generation. The `dg-error` and multiline output comments are the contract consumed by DejaGNU.

## Risks
These tests are sensitive to region-inference refinements, move-path modeling, and diagnostic wording. A soundness regression could allow one of the bad borrows or moves to pass, while a purely diagnostic regression could move the caret or wording enough to fail the test despite equivalent semantics.

## Test/build signals
Expected diagnostics include error: use of moved value. The file does not produce a runnable binary; success is reaching the borrow-check stage and matching the annotated diagnostics.
