# Research: sources/gcc/libgcc/unwind-dw2-fde.c

## Purpose
This file implements registration, deregistration, classification, sorting, and lookup of DWARF Frame Description Entries (FDEs). It is the metadata-discovery layer under the DWARF unwinder.

## Important APIs/Data Structures
- Public registration APIs: `__register_frame_info[_bases]`, `__register_frame`, `__register_frame_info_table[_bases]`, `__register_frame_table`, `__deregister_frame_info[_bases]`, and `__deregister_frame`.
- Lookup API: `_Unwind_Find_FDE`.
- Core structures come from `unwind-dw2-fde.h`: `struct object`, `struct fde_vector`, `struct dwarf_cie`, `struct dwarf_fde`, and `struct dwarf_eh_bases`.
- Optional fast-path indexes use `registered_frames` and `registered_objects` B-trees from `unwind-dw2-btree.h`.

## Control Flow
- Registration stores raw `.eh_frame` sources inside `struct object` records; with the atomic fast path it also registers PC ranges in B-trees immediately.
- `init_object` lazily classifies FDE encodings, counts entries, filters removed COMDAT/link-once ranges, allocates a sortable vector, and sorts FDEs via radix sort or heapsort.
- `search_object` uses binary search over the sorted vector when possible, otherwise falls back to linear scans.
- `_Unwind_Find_FDE` finds the containing object, lazily initializes it if needed, searches for the matching FDE, and fills the caller’s `dwarf_eh_bases`.

## Dependencies
- Includes pointer-decoding helpers from `unwind-pe.h`, thread primitives from `gthr.h`, and DWARF definitions from `dwarf2.h`.
- Fast-path behavior depends on atomic/CAS and thread-mutex support macros.

## Integration Points
- Called by `unwind-dw2.c` to turn a program counter into a CIE/FDE pair plus text/data/function bases.
- Shared with `unwind-dw2-fde-dip.c`, which includes this file to reuse the registered-frame implementation.

## Risks
- The code manages two substantially different concurrency models: old mutex-protected linked lists and new optimistic B-tree lookup.
- Classification/sorting must correctly handle mixed encodings and “removed” link-once functions, or lookups will silently miss valid frames.
- Deregistration during shutdown is special-cased via `in_shutdown`; lifetime mistakes here would be difficult to debug.

## Test/Build Signals
- Build shape changes with `ATOMIC_FDE_FAST_PATH`, thread support, and optional object-end extensions.
- Useful validation signals are frame registration tests, deregistration tests, and unwinding across both table-based and array-based registration inputs.
