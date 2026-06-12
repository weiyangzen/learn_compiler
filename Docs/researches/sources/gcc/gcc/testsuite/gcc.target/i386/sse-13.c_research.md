# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-13.c

## Purpose
This compile-only optimization test forces intrinsic inline definitions to materialize as ordinary functions so GCC verifies that optimized intrinsic wrappers reference the correct builtins.

## Important APIs/Data Structures
The file includes `<mm_malloc.h>`, then defines away `extern` and `__inline`. It also redefines a large set of builtin names that normally require immediate operands so they can be called with fixed constants in generated functions.

## Control Flow
After the macro rewrites, included intrinsic headers expose bodies that are compiled rather than inlined away. The translation unit consists primarily of macro-based builtin substitutions and intrinsic header content, so the compiler ends up checking a broad swath of intrinsic wrappers at `-O2`.

## Dependencies
It depends on x86 intrinsic headers, optimization-enabled compilation, and the `bind_pic_locally` option set by the testsuite.

## Integration Points
This is a meta-test of header-to-builtin wiring across many ISA extensions, complementing `sse-12.c`'s parse-only coverage and `sse-14.c`'s non-optimized materialization.

## Risks
The file is intentionally enormous and macro-heavy, making maintenance difficult. Because it spans many features, breakage can come from unrelated header changes far outside classic SSE.

## Test/Build Signals
Success is compile-only completion at `-O2` with no implicit-function or builtin-mismatch failures after the macro transformations.
