# Research: sources/gcc/libgcc/vtv_start_preinit.c

## Purpose
This file is the preinit-array form of the vtable verification start marker. It opens `.vtable_map_vars` for writing before normal constructors run and defines the aligned start boundary of that section.

## Important APIs/Data Structures
- Defines `__VLTUnprotectPreinit`.
- Exports aligned `_vtable_map_vars_start` in `.vtable_map_vars`.
- Publishes `__preinit` in `.preinit_array` to schedule the permission change.

## Control Flow
- Loader preinit processing calls `__VLTUnprotectPreinit`, which requests read-write access for the vtable verification section.
- The aligned start symbol ensures section-page isolation just like `vtv_start.c`.

## Dependencies
- Depends on `vtv-change-permission.h`.
- Requires working `.preinit_array` support from the toolchain and loader.

## Integration Points
- Pairs with `vtv_end_preinit.c` for an all-preinit startup sequence.
- Serves the same section-layout role as `vtv_start.c`, but with earlier scheduling.

## Risks
- Preinit use makes startup sequencing stricter and potentially less portable.
- The design still depends on link-order guarantees so the start symbol is the first entity in `.vtable_map_vars`.

## Test/Build Signals
- Validation should inspect `.preinit_array` ordering and verify the section becomes writable before any constructor-time updates.
- Binary layout checks should confirm alignment and isolation of the named section.
