# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_ppmd7_private.h

## Purpose
Defines the private types, bounds, and function-table interface for the PPMd7 codec implementation.

## Important APIs/data structures
- Limits: `PPMD7_MIN_ORDER`, `PPMD7_MAX_ORDER`, `PPMD7_MIN_MEM_SIZE`, `PPMD7_MAX_MEM_SIZE`.
- `CPpmd7_Context` and `CPpmd7_Context_Ref`: model context layout with statistics reference and suffix link.
- `CPpmd7`: full model state including contexts, memory arena, free lists, probability tables, and escape summaries.
- Range-coder structs: `IPpmd7_RangeDec`, `CPpmd7z_RangeDec`, `CPpmd7z_RangeEnc`.
- `IPpmd7`: exported vtable of constructor, allocator, init, decode, and encode operations.
- `extern const IPpmd7 __archive_ppmd7_functions`.

## Control flow
This header does not execute logic directly, but it defines the data layout that the implementation in `archive_ppmd7.c` mutates. The function-table design lets callers access the codec through a stable indirection point rather than through many standalone functions.

## Dependencies
- `archive_ppmd_private.h` for shared integer types, byte-stream interfaces, probability helpers, and state references.
- Internal build guard `__LIBARCHIVE_BUILD`.

## Integration points
Consumers that embed or invoke the PPMd7 codec include this header to allocate model objects and call through `__archive_ppmd7_functions`. It also defines the ABI between the implementation and any format-layer wrappers.

## Risks
The packed internal layout is critical; any mismatch between this header and `archive_ppmd7.c` would corrupt the codec. The exposed function table makes ABI drift possible if fields are reordered or extended without updating all users.

## Test/build signals
Compilation must keep this header and the implementation synchronized. Integration tests that exercise the function table rather than direct symbols help confirm the interface remains coherent.

