# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature.h

## Purpose
This header declares the immutable feature metadata object used throughout GCC Rust's feature-gating pipeline.

## Important APIs/Data Structures
- `Feature::State` captures accepted, active, removed, and stabilized states.
- `Feature::Name` is generated from `rust-feature-defs.h`.
- Accessors expose string name, enum name, state, and optional issue number.
- Static helpers support string parsing and feature lookup.

## Control Flow
- Runtime use is lookup-oriented rather than mutation-oriented; instances are created only inside the static feature table.

## Dependencies
- Includes edition types and `tl::optional`.
- Pulls in `rust-feature-defs.h` to define the `Name` enum.

## Integration Points
- Central metadata type for feature collection, gating, and error-message generation.
- Supports edition- and reason-related fields even where only issue numbers are currently consumed externally.

## Risks
- The static-table design means all feature metadata changes require rebuild/regeneration, not runtime configuration.
- Raw `const char *` optional reason storage depends on generated literal lifetime.

## Test/Build Signals
- Interface correctness is exercised widely because many subsystems include this header.
- Lookup behavior is validated by feature-gating tests and compile-time macro expansion.
