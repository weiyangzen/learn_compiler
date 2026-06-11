# Research: sources/binutils-gdb/libiberty/obstack.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/obstack.c`
- Purpose: runtime backing for `obstack.h` macros, implementing chunked object-stack allocation, chunk growth, rollback free, debug membership checks, memory accounting, and the default allocation-failure handler.
- Important symbols/configuration: `_obstack_begin`, `_obstack_begin_1`, `_obstack_newchunk`, `_obstack_free`, `_obstack_allocated_p`, `_obstack_memory_used`, `obstack_alloc_failed_handler`. Build-time behavior is heavily gated by `_LIBC`, `_OBSTACK_INTERFACE_VERSION`, `_GNU_OBSTACK_INTERFACE_VERSION`, `_OBSTACK_ELIDE_CODE`, `_OBSTACK_NO_ERROR_HANDLER`, and compiler/alignment feature macros.
- Dependencies: `obstack.h`/`config.h`, allocator callbacks stored in `struct obstack`, `__PTR_ALIGN`, `memcpy`, `abort`, `exit`, optional gettext/libintl, and glibc-only `__fxprintf`.
- Integration role: shared low-level storage primitive used across GNU codebases; callers normally use macros in `obstack.h`, while this file supplies the out-of-line helpers and ABI-sensitive implementation.
- Risks: ABI compatibility is explicitly called out; changing function signatures or struct assumptions requires interface-version coordination. `_obstack_newchunk` does overflow-aware sizing, but chunk sizing and alignment rules are subtle. Failure handler is expected not to return. `_obstack_free` aborts on foreign pointers.
- Study notes: note the dual callback ABI (`plain` vs `extra_arg`), the optimization that frees the old chunk when it contained only the moved object, and the libc-elision block that avoids duplicate code when host glibc already provides a compatible obstack.
