# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature-store.cc

## Purpose
This file implements a tiny singleton queue used to defer feature-gate diagnostics until crate features are known.

## Important APIs/Data Structures
- `EarlyFeatureGateStore::get()` returns a process-global singleton.
- `add(...)` queues `(Feature::Name, Error)` pairs.
- `get_error()` pops the next queued error.

## Control Flow
- Callers push potential feature errors during earlier parsing/lowering stages.
- `FeatureGate::check` later drains the queue and re-runs those checks against the actual crate feature set.

## Dependencies
- Depends only on the store declaration and standard queue behavior.

## Integration Points
- Tightly coupled with `rust-feature-store.h` and `FeatureGate::check`.

## Risks
- Global singleton state requires disciplined use across compilations/contexts.
- The queue API assumes callers check `has_error()` before `get_error()`.

## Test/Build Signals
- The signal is functional: deferred diagnostics should appear only after feature collection.
- No local assertions or tests are present.
