# Research: sources/gcc/gcc/hierarchical_discriminator.h

## Purpose
Declares the public API and data model for GCC's hierarchical discriminator scheme, which augments source locations with base, multiplicity, and copy-ID components to distinguish duplicated or widened code.

## Important APIs/data structures
- Public APIs: `assign_discriminators_to_stmt`, `assign_discriminators_to_bb`, `assign_discriminators_to_loop`, `allocate_copyid_base`, `free_copyid_allocator`.
- `copyid_allocator`: per-function allocator state containing `location_map` and an `initialized` flag.
- The header comment documents the 32-bit discriminator layout: base, multiplicity, copy ID, and reserved bits.

## Control flow
This file only declares interfaces, but it defines the conceptual flow: passes preserve base discriminators, update multiplicity/copy-ID fields on statements/blocks/loops, and reserve copy-ID ranges per source location through `allocate_copyid_base`.

## Dependencies
- Includes `config.h`, `system.h`, `coretypes.h`, `gimple.h`, `tree.h`, `basic-block.h`, and `input.h`.
- Depends on `hash_map` and `int_hash` types via the `copyid_allocator` field declaration.

## Integration points
- Used by middle-end transformations that duplicate code while preserving source provenance.
- The loop-level helper is aimed at loop versioning/vectorization style passes.
- `function` instances are expected to own and later release a `copyid_allocator`.

## Risks
- The documented bit layout is part of the contract; changing the encoding elsewhere without updating this header would mislead clients.
- The `copyid_allocator` declaration bakes in a specific hash-map key/value choice, so API consumers inherit the sentinel constraints of `int_hash<location_t, UNKNOWN_LOCATION, UNKNOWN_LOCATION>`.

## Test/build signals
- No direct tests.
- Successful compilation requires consistent discriminator component definitions and `function` support in the wider GCC codebase.
