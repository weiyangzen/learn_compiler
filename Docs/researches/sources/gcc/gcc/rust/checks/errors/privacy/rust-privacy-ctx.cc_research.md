# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-privacy-ctx.cc

## Purpose
This implementation provides storage for reachability levels computed during the privacy pass and includes a selftest for basic update semantics.

## Important APIs/Data Structures
- `PrivacyContext::update_reachability(...)` inserts or raises a node's reach level.
- `lookup_reachability(...)` returns a pointer to the stored `ReachLevel`, if any.
- `reachability_map` keys by `DefId`.

## Control Flow
- `update_reachability` looks up an existing entry and either updates it through `insert_if_higher` or inserts a new one.
- The selftest under `CHECKING_P` verifies first insert and later upgrade from `Unreachable` to `Reachable`.

## Dependencies
- Depends on `rust-privacy-ctx.h` and GCC selftest support.

## Integration Points
- Used by `ReachabilityVisitor` to record visible items and dependent trait references.

## Risks
- Reachability only ever increases; there is no downgrade path.
- The map is keyed by `DefId`, so correctness depends on stable mapping creation elsewhere.

## Test/Build Signals
- Includes explicit selftest coverage guarded by `CHECKING_P`.
- Assertions in the selftest validate the monotonic update contract.
