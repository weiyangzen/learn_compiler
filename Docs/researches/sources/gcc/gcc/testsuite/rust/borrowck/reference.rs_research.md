# Research: sources/gcc/gcc/testsuite/rust/borrowck/reference.rs

## Purpose
This file is a GCC Rust borrow-check regression for borrows stored inside wrapper structs and later reborrowed or reused. It is compiled only through the borrow-checking stage and uses inline DejaGNU diagnostics to lock down the expected acceptance or rejection points.

## Important APIs/data structures
Traits: `Sized`. Structs: `Reference`, `ReferenceMut`. Functions: `new`, `immutable_borrow_while_immutable_borrowed_struct`, `immutable_borrow_while_mutable_borrowed_struct`, `mutable_borrow_while_immutable_borrowed_struct`, `mutable_borrow_while_mutable_borrowed_struct`, `immutable_reborrow_while_immutable_borrowed_struct`, `immutable_reborrow_while_mutable_borrowed_struct`, `mutable_reborrow_while_immutable_borrowed_struct`, `read_while_mutable_borrowed_struct`, `write_while_borrowed_struct`, and 1 more. Feature gates in use: `no_core`, `lang_items`. Stub lang items: `sized`.

## Control flow
The file encodes its scenarios as separate functions such as `new`, `immutable_borrow_while_immutable_borrowed_struct`, `immutable_borrow_while_mutable_borrowed_struct`, `mutable_borrow_while_immutable_borrowed_struct`, `mutable_borrow_while_mutable_borrowed_struct`, `immutable_reborrow_while_immutable_borrowed_struct`, `immutable_reborrow_while_mutable_borrowed_struct`, `mutable_reborrow_while_immutable_borrowed_struct`, `read_while_mutable_borrowed_struct`, `write_while_borrowed_struct`, and 1 more. Each function creates a precise ownership or lifetime pattern and then places the expected error on the use site that should fail.

## Dependencies
The test depends on the Rust front end honoring `-frust-compile-until=compilation -frust-borrowcheck` plus caret and line-number diagnostics. Feature scaffolding: `no_core`, `lang_items`. Lang-item scaffolding: `sized`.

## Integration points
It lives under `testsuite/rust/borrowck`, so its direct integration point is the borrow-checker diagnostic pipeline rather than code generation. The `dg-error` and multiline output comments are the contract consumed by DejaGNU.

## Risks
These tests are sensitive to region-inference refinements, move-path modeling, and diagnostic wording. A soundness regression could allow one of the bad borrows or moves to pass, while a purely diagnostic regression could move the caret or wording enough to fail the test despite equivalent semantics.

## Test/build signals
Expected diagnostics include error: use of borrowed value, error: Cannot reborrow immutable borrow as mutable. The file does not produce a runnable binary; success is reaching the borrow-check stage and matching the annotated diagnostics.
