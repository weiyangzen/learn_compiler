# Research: sources/gcc/include/obstack.h

## Purpose
This header defines the GNU obstack interface: a macro-heavy allocator for building variable-sized objects inside larger chunks, then finalizing them into stable addresses. It is designed for workloads like symbol/string accumulation where many small objects and occasional growth are expected.

## Important APIs/Data Structures
`struct _obstack_chunk` links chunk storage through `prev` and exposes the usable region through `contents`. `struct obstack` tracks the active chunk, growing object bounds (`object_base`, `next_free`, `chunk_limit`), alignment, chunk allocation callbacks, and state bits such as `use_extra_arg` and `maybe_empty_object`.

Extern entry points are `_obstack_begin`, `_obstack_begin_1`, `_obstack_newchunk`, `_obstack_free`, and `_obstack_memory_used`. Public use is mostly via macros: `obstack_init`, `obstack_begin`, `obstack_grow`, `obstack_grow0`, `obstack_1grow`, `obstack_blank`, `obstack_finish`, `obstack_alloc`, `obstack_copy`, `obstack_copy0`, `obstack_free`, and query helpers like `obstack_object_size`, `obstack_room`, and `obstack_empty_p`.

## Control Flow
Typical use is: initialize an `obstack`, append bytes/items into the current in-progress object, let `obstack_*grow*` trigger `_obstack_newchunk` when space runs out, then call `obstack_finish` to align and freeze the object while advancing `object_base` to the next allocation point. `obstack_free` either rewinds inside the current chunk or delegates to `_obstack_free` for broader unwinding. Error handling is externalized through `obstack_alloc_failed_handler`.

## Dependencies
The header depends on `<stddef.h>` and `<string.h>`, plus compiler conditionals for GNU C expression statements and attributes. It also assumes the embedding translation unit provides `obstack_chunk_alloc` and `obstack_chunk_free` with matching signatures.

## Integration Points
This file is a public allocation substrate for clients that want arena-like object construction without pulling in a full allocator abstraction. Integration hinges on supplying chunk alloc/free callbacks, respecting alignment assumptions, and using the macro API instead of calling internals directly.

## Risks
The header explicitly warns against side effects in macro arguments because many expressions are evaluated multiple times in nontrivial macros. Misconfigured alignment or callback signatures can corrupt memory. `obstack_finish` and fast-grow helpers rely on callers to respect room/alignment invariants, and `obstack_free` allows coarse rewinding semantics that can invalidate later objects if misused.

## Test/Build Signals
Compatibility branches exist for `_OBSTACK_INTERFACE_VERSION` and non-GNU compilers, which signals that build portability is part of the contract. The presence of extern declarations without implementation indicates consumers must link against `obstack.c` or equivalent runtime support. The header also preserves obsolete fields such as `alloc_failed` for binary compatibility, which is a maintenance signal for ABI-sensitive builds.
