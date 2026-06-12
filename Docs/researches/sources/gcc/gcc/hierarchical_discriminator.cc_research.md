# Research: sources/gcc/gcc/hierarchical_discriminator.cc

## Purpose
Implements location-discriminator rewriting for duplicated or vectorized code and manages per-function allocation of hierarchical copy IDs so later duplications remain distinguishable in debug/profile metadata.

## Important APIs/data structures
- Public entry points: `assign_discriminators_to_stmt`, `assign_discriminators_to_bb`, `assign_discriminators_to_loop`, `allocate_copyid_base`, `free_copyid_allocator`.
- Internal helpers: `update_location_discriminator`, `record_existing_copyid`, `init_copyid_allocator`.
- Uses `copyid_allocator` hanging off `function::copyid_alloc`, backed by `hash_map<int_hash<location_t, UNKNOWN_LOCATION, UNKNOWN_LOCATION>, unsigned int>`.

## Control flow
Discriminator assignment reads the current location, extracts components, optionally multiplies multiplicity, optionally overwrites `copyid`, then writes the updated location back. Basic-block and loop helpers apply that transformation to PHIs, regular GIMPLE statements, and edge `goto_locus` metadata. Copy-ID allocation lazily initializes a per-function map by scanning all existing GIMPLE or RTL locations, recording the next usable copy ID per pure location, then handing out reserved copy-ID ranges with `stride`-based increments.

## Dependencies
- Includes GIMPLE, CFG, loop, function, RTL, and diagnostic headers plus `hierarchical_discriminator.h`.
- Relies on location/discriminator helpers such as `get_discriminator_components_from_loc`, `location_with_discriminator_components`, `get_pure_location`, `get_discriminator_from_loc`, and discriminator bitfield macros like `DISCR_COPYID_MASK`.
- Uses global current-function state through `cfun` and `current_ir_type()`.

## Integration points
- Intended for loop versioning, vectorization, unrolling, inlining/LTO carryover, and any pass that duplicates statements or blocks while wanting debuginfo/profile distinguishability.
- The allocator is explicitly per-function and must be freed when the function object is destroyed.
- Supports both GIMPLE and RTL scans when seeding copy-ID state.

## Risks
- `allocate_copyid_base` returns `1` as a default when no function or no known location exists, which can collapse unrelated fallback cases onto the same copy ID.
- Multiplicity and copy-ID fields clamp at `DISCR_MULTIPLICITY_MAX` and `DISCR_COPYID_MAX`, so heavy duplication loses precision rather than failing loudly.
- The allocator map keys on pure source locations; unrelated transformations at the same location intentionally share a counter stream.
- Correctness depends on `function` owning a `copyid_alloc` field and on callers remembering to invoke `free_copyid_allocator`.

## Test/build signals
- No selftests in this file.
- Build signal is mostly successful integration with passes that mutate `gimple_location`, `goto_locus`, and RTL `INSN_LOCATION`.
- The code contains explicit comments about LTO/inlining reuse, indicating it is meant to survive multi-pass and imported-IR scenarios rather than standalone unit tests.
