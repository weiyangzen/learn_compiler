# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-borrow-checker.h

## Purpose
This header declares the public borrow-checking pass entry point for HIR crates.

## Important APIs/Data Structures
- `HIR::BorrowChecker` stores a single option, `enable_dump_bir`.
- `go(HIR::Crate&)` performs borrow checking over the entire crate.

## Control Flow
- Construction captures whether debug dumps should be emitted.
- The actual pass logic lives in `rust-borrow-checker.cc`.

## Dependencies
- Only depends on `rust-hir.h` at declaration time.

## Integration Points
- Instantiated by whatever pass manager or semantic-analysis stage triggers borrow checking.
- Its dump flag influences both BIR dumping and Polonius fact dumping downstream.

## Risks
- The interface is intentionally narrow, so almost all behavioral coupling is hidden in the implementation.
- No extension points exist here for partial-crate or per-function checking.

## Test/Build Signals
- Header changes will ripple into pass construction sites.
- Runtime coverage comes entirely from the implementation path in `rust-borrow-checker.cc`.
