# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-borrow-checker-diagnostics.h

## Purpose
This header declares the adapter that converts raw Polonius error results into user-facing Rust diagnostics.

## Important APIs/Data Structures
- `BorrowCheckerDiagnostics` stores references to the originating `HIR::Function`, `BIR::Function`, immutable `Polonius::Facts`, and three result vectors for move, loan, and subset errors.
- `report_errors()` is the public entry point.
- Private helpers break reporting into move, loan, and subset categories.
- `LabelLocationPair` and `multi_label_error(...)` support multi-span diagnostics.

## Control Flow
- The class is constructed with already materialized Polonius results.
- Reporting is pull-based: callers create the object once, then invoke `report_errors()`.

## Dependencies
- Includes Polonius runtime headers, `rust-bir.h`, `rust-hir-item.h`, and `text-range-label.h`.
- Exposes Polonius result shapes directly in its constructor signature.

## Integration Points
- Used only after BIR fact generation and Polonius execution complete.
- Depends on `BIR::Function::region_hir_map` to resolve subset errors into HIR lifetime parameters.

## Risks
- The API keeps borrowed references to result vectors; ownership must outlive the diagnostics object.
- Constructor signatures are tightly coupled to current Polonius FFI result container formats.

## Test/Build Signals
- Build-time compatibility with Polonius headers is a key signal.
- Runtime behavior is covered indirectly by borrow-checker error-reporting tests.
