# Research: sources/gcc/libgcc/config/nvptx/nvptx-malloc.h

## Purpose
This header declares NVPTX-specific allocation wrapper functions used by runtime code.

## Important APIs/Data Structures
It declares `__nvptx_free(void *)`, `__nvptx_malloc(size_t)`, and `__nvptx_realloc(void *, size_t)`. There are no data structures or inline helpers.

## Control Flow
The file contains no executable logic; it only publishes prototypes.

## Dependencies
The declarations require `size_t` to be visible from the includer. The actual implementations live elsewhere.

## Integration Points
Runtime code that wants allocator indirection on NVPTX can include this header instead of binding directly to generic `malloc`/`free`/`realloc`.

## Risks
Because the header does not include a standard type header itself, include order matters. ABI mismatches between these declarations and their definitions would surface only at compile or link time.

## Test/Build Signals
Useful signals are clean compilation from all includers and successful linkage against the corresponding allocator wrapper implementations.
