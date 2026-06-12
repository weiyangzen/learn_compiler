# Research: sources/cmake/Utilities/cmzlib/zutil.h

## Purpose

`zutil.h` is zlib's private internal support header. It centralizes hidden-visibility annotations, internal typedef shortcuts, shared constants, error-reporting macros, debug tracing hooks, allocation helpers, and portability wrappers used by implementation files such as deflate and inflate.

## Important APIs and Data Structures

Important definitions include `ZLIB_INTERNAL`, `uch`/`ush`/`ulg` typedefs, `z_errmsg` and `ERR_MSG()`, `ERR_RETURN()`, compression constants like `STORED_BLOCK`, `STATIC_TREES`, `DYN_TREES`, `MIN_MATCH`, `MAX_MATCH`, and `PRESET_DICT`, memory wrappers `zmemcpy`/`zmemcmp`/`zmemzero`, debug macros `Assert`, `Trace`, `Tracev`, and allocation helpers `ZALLOC`, `ZFREE`, `TRY_FREE`, `zcalloc`, and `zcfree`.

## Control Flow

This header has no runtime algorithm of its own, but its compile-time flow is important. It conditionally selects hidden symbol visibility, standard-library includes, 64-bit integer typedefs, OS-specific `OS_CODE` and file-opening behavior, fallback memory-function declarations when libc support is missing, and optional debug instrumentation when `ZLIB_DEBUG` is enabled.

## Dependencies

`zutil.h` includes `zlib.h` and conditionally standard headers like `<stddef.h>`, `<string.h>`, and `<stdlib.h>`. It depends on configuration macros from `zconf.h`, and many implementation files depend on it for shared constants and utility declarations.

## Integration Points

This header sits beneath most zlib `.c` files. `trees.c` uses its debug and memory macros, `zutil.c` provides implementations for declarations made here, and inflate/deflate files use the block constants, allocator wrappers, and hidden-linkage annotation it defines. Applications are explicitly warned not to include it.

## Risks

Because the file mixes portability, debugging, and internal API glue, seemingly small macro edits can have wide consequences. The `ERR_RETURN()` contract assumes a valid stream object, the debug macros disappear entirely in non-debug builds, and the fallback memory-function logic must stay synchronized with `zutil.c`. The private status of the header also means external users should not rely on it, but vendoring mistakes can expose that dependency.

## Test/Build Signals

Signals are mostly indirect: successful internal compilation across supported compilers, correct hidden-symbol behavior when `HAVE_HIDDEN` is used, working debug traces under `ZLIB_DEBUG`, and successful linking of files that rely on fallback memory and allocator declarations from this header.
