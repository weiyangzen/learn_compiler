# Research: sources/bison/src/Sbitset.c

- Purpose: Implements allocation, destruction, emptiness checking, and debug printing for the lightweight `Sbitset` representation.
- Important APIs/data structures: `Sbitset__new`, `Sbitset__new_on_obstack`, `Sbitset__delete`, `Sbitset__isEmpty`, and `Sbitset__fprint`.
- Control flow: Allocation paths either zero-initialize heap storage with `xcalloc` or manually clear obstack-allocated bytes; `Sbitset__isEmpty` scans all full bytes and masks the tail byte; `Sbitset__fprint` uses `SBITSET__FOR_EACH` to emit set indices.
- Dependencies: `Sbitset.h`, `system.h`, `xcalloc`, `obstack_alloc`, and stdio formatting.
- Integration points: Supports both regular heap lifetimes and obstack lifetimes, which matches the mixed ownership patterns used by IELR annotation construction.
- Risks: The implementation assumes `nbits` is nonzero and would mis-handle the last-byte mask otherwise; the obstack allocator path explicitly zeroes memory because `obstack_alloc` does not.
- Test/build signals: `aver(nbits)` guards the public allocators, and `Sbitset__fprint` is the primary manual-debug signal when validating contributor sets.
