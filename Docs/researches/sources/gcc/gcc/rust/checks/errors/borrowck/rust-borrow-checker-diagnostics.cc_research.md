# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-borrow-checker-diagnostics.cc

## Purpose
This implementation translates Polonius output back into GCC Rust diagnostics. It reports move errors, borrow-use conflicts, and subset/lifetime constraint failures using source locations recovered from BIR and HIR metadata.

## Important APIs/Data Structures
- `BorrowCheckerDiagnostics::report_errors()` sequences all error classes.
- `report_move_errors`, `report_loan_errors`, and `report_subset_errors` each consume one Polonius result vector.
- `get_statement`, `get_loan`, and `get_lifetime_param` map Polonius IDs back to compiler objects.
- `multi_label_error` builds a `rich_location` with multiple labeled ranges.

## Control Flow
- Move errors look up the failing point, then scan `facts.path_moved_at_base` to annotate prior move sites for the same path.
- Loan errors label both the loan-issuance location and the later use site.
- Subset errors are deduplicated by origin pair before reporting, then mapped to lifetime parameter definitions and the enclosing function location.
- Point decoding uses `Polonius::FullPoint::extract_stmt` and `extract_bb`.

## Dependencies
- Depends on `rust-borrow-checker-diagnostics.h`, Polonius FFI helpers, and GCC diagnostics support.
- Uses BIR function layout and the `region_hir_map` built earlier in the pipeline.

## Integration Points
- Instantiated by `BorrowChecker::go` after `polonius_run`.
- Relies on the exact fact relations emitted by `FactCollector`, especially move-path bookkeeping.

## Risks
- Duplicate move and subset reporting are partially mitigated, but move deduplication is still relation-scan based.
- Diagnostics assume Polonius points always decode to valid block/statement indices.
- Error strings are still generic; comments indicate room for more specific hints.

## Test/Build Signals
- No local tests are present.
- Diagnostics can be inspected through compiler test cases and by enabling BIR/fact dumps to correlate reported locations with generated facts.
