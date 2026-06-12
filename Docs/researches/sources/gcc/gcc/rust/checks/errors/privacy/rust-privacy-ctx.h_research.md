# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-privacy-ctx.h

## Purpose
This header declares the reachability context shared across privacy analysis.

## Important APIs/Data Structures
- `ReachLevel` enum distinguishes `Unreachable` and `Reachable`.
- `PrivacyContext` owns a `std::unordered_map<DefId, ReachLevel>`.
- Public API: `update_reachability(...)` and `lookup_reachability(...)`.
- Under `CHECKING_P`, `selftest::rust_privacy_ctx_test()` is declared.

## Control Flow
- The context acts as mutable shared state for the reachability visitor.

## Dependencies
- Includes HIR mappings and the top-level privacy pass header.

## Integration Points
- Passed by reference into `ReachabilityVisitor`.

## Risks
- The header comments discuss visibility but the actual stored quantity is reachability, so callers need to distinguish the concepts carefully.

## Test/Build Signals
- Selftest declaration is a strong signal that this unit has explicit low-level verification.
