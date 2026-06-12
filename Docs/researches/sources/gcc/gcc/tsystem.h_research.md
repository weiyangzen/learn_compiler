# Research: sources/gcc/gcc/tsystem.h

## Purpose
This header centralizes basic system-header setup for GCC target-side code, especially in configurations where libc headers may be suppressed. It normalizes a small runtime environment and defines assertion and utility macros used broadly across GCC.

## Important APIs/Data Structures
Important surface area includes the `inhibit_libc` split, fallback declarations for `malloc`, `calloc`, `realloc`, `free`, `atexit`, `strlen`, `memcpy`, and `memset`, the `_GNU_SOURCE` define, the `gcc_assert` and `gcc_unreachable` macros, the `alloca` remap to `__builtin_alloca`, and inclusion of `filenames.h`. There are no custom classes or containers here.

## Control Flow
The file is entirely preprocessor-driven. If `inhibit_libc` is set, it exposes just enough declarations and macros to compile without full system headers; otherwise it includes normal headers like `stdio.h`, `errno.h`, `string.h`, `stdlib.h`, and `unistd.h`. Assertion behavior also changes with `ENABLE_RUNTIME_CHECKING`: checked builds trap on failed predicates, while unchecked builds compile predicates away but still reference them to suppress unused-variable warnings.

## Dependencies
It depends on target configuration macros supplied by GCC's configure/build system and on `filenames.h` for path handling macros. It also deliberately constrains interaction with `getopt.h` by predefining `HAVE_DECL_GETOPT`.

## Integration Points
This header sits near the bottom of the dependency graph and is included by many implementation files through `system.h`. Its decisions affect portability, libc independence during bootstrap stages, and the semantics of debug assertions used throughout the compiler.

## Risks
Changes here have wide blast radius. Incorrect fallback prototypes can cause ABI mismatches in bootstrap configurations. Assertion macro changes can hide bugs or create false build failures. The header also mixes portability concerns with low-level runtime assumptions, so platform-specific regressions can appear far from the edit site.

## Test/Build Signals
The strongest signal is successful bootstrap across configurations, especially `inhibit_libc` builds. Assertion behavior is exercised indirectly across the whole compiler. Failures typically appear as compile errors, missing declarations during early build stages, or target-specific runtime issues.
