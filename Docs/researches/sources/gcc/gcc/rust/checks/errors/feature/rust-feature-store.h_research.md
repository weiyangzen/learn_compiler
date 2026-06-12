# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature-store.h

## Purpose
This header declares a deferred-error store for feature gating, used when the compiler sees a potentially gated construct before it knows the crate's enabled feature list.

## Important APIs/Data Structures
- `EarlyFeatureGateStore` wraps `std::queue<std::pair<Feature::Name, Error>> potential_errors`.
- Public methods: singleton `get()`, `add(...)`, `has_error()`, and `get_error()`.

## Control Flow
- Errors are enqueued early and replayed later.

## Dependencies
- Includes system utilities, diagnostics `Error`, and `Feature`.

## Integration Points
- Feeds `FeatureGate::check`.
- Can be used by earlier parser or attribute-analysis code that cannot yet definitively accept or reject a feature use.

## Risks
- The singleton design makes state lifetime global to the process.
- It stores full `Error` objects, so changes to diagnostics payload semantics can affect replay behavior.

## Test/Build Signals
- Compile-time type compatibility with `Error` and `Feature::Name` is the main static signal.
- Functional behavior is validated by deferred-feature regression cases.
