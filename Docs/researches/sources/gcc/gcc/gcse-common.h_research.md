# Research: sources/gcc/gcc/gcse-common.h

## Purpose
`gcse-common.h` declares the small shared interface between the standard GCSE implementation and the post-reload GCSE implementation. It packages the common data structures needed for memory-store tracking and exposes the helper functions implemented in `gcse-common.cc`.

## Important APIs/Data Structures
- `typedef vec<rtx_insn *> vec_rtx_heap` is a convenience alias for vectors of RTL instructions.
- `struct modify_pair` stores:
  - `dest`: the original memory destination RTL
  - `dest_addr`: the canonicalized address of that destination
- `typedef vec<modify_pair> vec_modify_pair_heap` is the vector form used for per-basic-block memory modifications.
- `struct gcse_note_stores_info` bundles an instruction pointer and a vector-of-`modify_pair` target for `note_stores` callbacks.
- Exported functions:
  `compute_transp` and `record_last_mem_set_info_common`.

## Control Flow
This is a declaration-only header, but the API shape implies the shared GCSE flow:
- scan instructions and record memory-modifying instructions/stores with `record_last_mem_set_info_common`
- compute whether an RTL expression is transparent through each block with `compute_transp`

Both functions are designed around caller-owned bitmaps and vectors, so the surrounding passes control iteration order and storage lifetime.

## Dependencies
The header depends on GCC RTL/dataflow container types such as `rtx`, `rtx_insn`, `sbitmap`, `bitmap`, and `vec`, all supplied by broader backend headers included by consumers.

## Integration Points
- Included by both normal GCSE and post-reload GCSE code paths.
- The declared structures are callback glue for `note_stores`-style processing.
- The function signatures show integration with per-basic-block bitmaps, store vectors, and canonical memory-address tracking maintained by the caller.

## Risks
- The interface is deliberately thin and type-heavy, so callers must already satisfy many invariants about bitmap sizing, block indexing, and RTL validity.
- `modify_pair` stores both raw and canonical forms of a destination; misuse or stale canonicalization would undermine the dependence checks performed later.
- Because the abstractions are backend-internal, API misuse is more likely to produce silent optimization errors than obvious user-facing failures.

## Test/Build Signals
- This header primarily contributes compile-time integration signals: consumers must include the right RTL/dataflow context for these declarations to make sense.
- The paired data structures and function signatures strongly suggest regression coverage should come from shared GCSE and post-reload GCSE optimization tests rather than unit tests.
