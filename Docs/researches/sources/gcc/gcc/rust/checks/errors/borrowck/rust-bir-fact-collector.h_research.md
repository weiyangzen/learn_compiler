# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-fact-collector.h

## Purpose
`FactCollector` lowers GCC Rust's borrow-checker IR (`BIR::Function`) into `Polonius::Facts`. It is the bridge between the compiler's local BIR model and the external Polonius engine used for non-lexical lifetime analysis.

## Important APIs/Data Structures
- `FactCollector::collect(Function&)` is the entry point. It initializes universal regions, walks statements, then walks places.
- Collector state includes `place_db`, `basic_blocks`, `current_bb`, `current_stmt`, `lhs`, and a `RegionBinder` seeded from `PlaceDB::peek_next_free_region()`.
- It emits into `Polonius::Facts`, especially `cfg_edge`, `loan_issued_at`, `loan_invalidated_at`, `subset_base`, `path_*`, and `var_*` relations.
- `PointPosition`, `get_point`, `get_current_point_start`, and `get_current_point_mid` encode CFG points into Polonius point integers.

## Control Flow
- `collect` creates a collector, seeds universal-region facts, then calls `visit_statemensts()` and `visit_places()`.
- Statement visiting builds CFG edges, dispatches by `Statement::Kind`, and then dispatches assignment RHS expressions through the BIR visitor interface.
- Expression visitors emit read/write/move/loan/subset facts for initializers, operators, borrows, plain assignments, and calls.
- Helper paths such as `issue_read_move`, `issue_write_deep`, `issue_loan`, `kill_borrows_for_place`, and `sanitize_constraints` encode borrow semantics and lifetime relations.

## Dependencies
- Depends on `rust-bir.h`, `rust-bir-place.h`, `rust-bir-visitor.h`, and `polonius/rust-polonius.h`.
- Uses `Resolver::TypeCheckContext` and variance analysis to derive region constraints from Rust types.
- Reads immutable BIR data; it does not mutate `PlaceDB`.

## Integration Points
- Called from `rust-borrow-checker.cc` after BIR building and before `Polonius::polonius_run`.
- Assumes `BIR::Builder` populated `PlaceDB`, loans, universal regions, and region-to-HIR mappings consistently.
- Its fact schema must stay aligned with the dump logic in `rust-borrow-checker.cc` and the diagnostics logic in `rust-borrow-checker-diagnostics.cc`.

## Risks
- The file contains several explicit `FIXME`/`TODO` markers around unwind handling, `drop_of_var_derefs_origin`, named regions, tuple/ADT field variance, and borrow killing precision.
- Some conflict checks are intentionally conservative and may over-invalidate loans.
- `sanitize_constraints` relies heavily on type-shape assumptions and uses `rust_unreachable()` for unsupported kinds.

## Test/Build Signals
- Header-only implementation means most behavior is validated indirectly by borrow-checker integration tests.
- `enable_dump_bir`/fact dumping in the driver provides a manual inspection path for generated Polonius facts.
- The dense use of assertions indicates debug builds are expected to catch mismatched region/vector sizes and invalid BIR structure.
