# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-place.h

## Purpose
This header defines the BIR place model: variables, temporaries, projections, scopes, and loans. It also provides `PlaceDB`, the central storage used by BIR construction and later borrow-checking fact generation.

## Important APIs/Data Structures
- ID wrappers: `PlaceId`, `LoanId`, `ScopeId`.
- `Place` models variables, temporaries, constants, fields, indexes, and dereferences, plus type, region, copy/drop, and borrow metadata.
- `Loan` stores `mutability`, borrowed `place`, and source `location`.
- `IndexVec<I, T>` provides typed indexed storage for places, scopes, and loans.
- `PlaceDB` owns `Places`, `Scopes`, `Loans`, constant lookup, current scope, and next free region state.

## Control Flow
- `PlaceDB` initializes an invalid place slot and a root scope.
- Place creation flows through `add_place`, which links path siblings/children, records locals, computes variance-driven region slots, and returns a new `PlaceId`.
- Higher-level helpers add variables, temporaries, constants, and projection paths, or reuse existing ones via `lookup_or_add_path`.
- Scope APIs (`push_new_scope`, `pop_scope`) maintain nested local visibility, while iteration helpers walk ancestor paths or projection subtrees.
- Loan insertion updates both the loan table and `borrowed_by` lists on the borrowed place and, for dereferences, the parent place.

## Dependencies
- Uses HIR/node mapping types, `TyTy::BaseType`, variance analysis, type-check context, and Polonius origin types.
- Relies on `rust-system.h` assertion/macros and numerous `TyTy` kind queries.

## Integration Points
- Embedded directly in `BIR::Function`.
- Consumed by the BIR builder, fact collector, and diagnostics layers.
- Region vectors created here must match later variance queries used during fact generation.

## Risks
- Several `TyTy` kinds are still handled with `TODO` or `rust_unreachable`, especially around copy semantics of ADTs, projections, closures, and dynamic types.
- `lookup_variable` is linear over all places.
- `is_in_scope` exists but is private and currently unused in the visible code.

## Test/Build Signals
- The file is header-only and depends on downstream tests to exercise behavior.
- Extensive assertions and typed wrappers help catch invalid IDs, size mismatches, and inconsistent type/projection reuse during debug runs.
