# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-privacy-check.h

## Purpose
This header declares the top-level privacy resolution pass for HIR crates.

## Important APIs/Data Structures
- `Privacy::Resolver` exposes one static method: `resolve(HIR::Crate&)`.

## Control Flow
- The implementation is intentionally centralized in the `.cc` file; this header provides only the public entry point.

## Dependencies
- Includes HIR nodes, statements, expressions, items, and type-check support.

## Integration Points
- Used by the semantic-analysis pipeline when privacy diagnostics and visibility bookkeeping should run.

## Risks
- The name `Resolver` overlaps conceptually with other resolver types in the compiler and relies on namespace qualification for clarity.

## Test/Build Signals
- Build coupling is low here; functional verification is entirely through the implementation path.
