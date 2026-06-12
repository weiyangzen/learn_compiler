# Research: sources/flex/src/buf.c

## Purpose
This file implements a small dynamically growing buffer abstraction used inside flex for both character buffers and arrays of pointers. It centralizes append/grow behavior for generated text and collected fragments.

## Important APIs/data structures
- Global buffers: `userdef_buf` and `top_buf`.
- Core operations: `buf_init`, `buf_destroy`, `buf_append`, `buf_strnappend`, `buf_strappend`, and `buf_prints`.
- Uses `struct Buf` from internal headers with fields such as `elts`, `nelts`, `elt_size`, and `nmax`.

## Control flow
- Buffers start empty in `buf_init`.
- String helpers route into the generic `buf_append`, which grows capacity to the next roughly 512-byte boundary.
- `buf_prints` formats a temporary string, appends it, then frees the temporary storage.

## Dependencies
- Depends on `flexdef.h` for allocation/error helpers like `allocate_array`, `reallocate_array`, and `flexfatal`.

## Integration points
- Supports accumulating user definitions, `%top` code, and other generated text fragments during scanner generation.
- Provides a reusable internal container without pulling in heavier abstractions.

## Risks
- The dual-use “string buffer or list buffer depending on `elt_size`” convention is flexible but easy to misuse.
- `buf_strnappend` relies on carefully compensating for copied NUL terminators.

## Test/build signals
- The file comment explicitly documents the two supported buffer modes, showing this abstraction is shared enough to need invariant documentation.
