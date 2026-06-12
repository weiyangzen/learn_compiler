# Research: sources/bison/src/named-ref.c

## Purpose
This file implements a tiny ownership wrapper for named symbol references in grammar rules. Its job is limited to allocation, copying, and freeing of `named_ref` records.

## Important APIs/Data Structures
The data structure is `named_ref`, which stores an interned identifier and a `location`. The APIs are `named_ref_new`, `named_ref_copy`, and `named_ref_free`.

## Control Flow
`named_ref_new` allocates a struct and copies the incoming `uniqstr` and `location` by value. `named_ref_copy` delegates to `named_ref_new`. `named_ref_free` releases only the struct, not the interned string, which is owned by the uniqstr subsystem.

## Dependencies
The file depends only on `named-ref.h` and the allocation helpers supplied through `system.h`.

## Integration Points
Grammar-reading or action-processing code can use this helper to attach source-located symbolic names to rule components without duplicating boilerplate. The location field ties named references into the broader diagnostic infrastructure.

## Risks
The simplicity is a strength, but ownership assumptions matter: `id` is not deep-copied, so callers must only pass stable interned strings. If future changes add heap-owned members, `named_ref_copy` and `named_ref_free` will need to evolve together.

## Test/Build Signals
`local.mk` compiles this file into the executable. Verification is mostly indirect through any parser features that report or manipulate named references without leaking or corrupting locations.
