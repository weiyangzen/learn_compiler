# Research: sources/gcc/fixincludes/system.h

## Purpose
`system.h` centralizes platform-conditional system includes and I/O/performance shims for `fixincludes`. It is the portability layer that normalizes libc declarations, unlocked stdio usage, filenames support, and fallback prototypes.

## Important APIs/Data Structures
- Unlocked stdio remapping macros such as `fopen`, `fdopen`, `freopen`, `getc`, `putc`, and `fprintf`.
- Fallback declarations for APIs that may exist without visible prototypes, such as `abort`, `memmem`, and `errno`.
- `S_ISREG` compatibility macro.
- Included utility headers `filenames.h`, `libiberty.h`, and `safe-ctype.h`.

## Control Flow
There is no runtime control flow beyond macro selection. The effective flow is compile-time:
1. Include order ensures `stdarg.h` appears before `stdio.h`.
2. If unlocked I/O is available and appropriate, many stdio calls are remapped to `_unlocked` variants.
3. Missing declarations are provided conditionally from Autoconf’s three-state `HAVE_DECL_*` macros.
4. String inline behavior is constrained with `__NO_STRING_INLINES`.

## Dependencies
- Driven heavily by `config.h`/Autoconf feature macros present before inclusion.
- Depends on libc/system headers such as `stdio.h`, `sys/types.h`, `fcntl.h`, `sys/stat.h`, `unistd.h`, and `string.h`.

## Integration Points
- Included transitively by almost every `fixincludes` C file via `fixlib.h`.
- Affects the semantics and performance of `load_file_data`, shell-server reads, output generation, and file comparisons.
- Ensures shared utility functions from libiberty and safe ctype helpers are available everywhere.

## Risks
- Aggressive stdio macro remapping can interact poorly with external headers or missing declarations on unusual platforms.
- The unlocked I/O optimization is correct for this single-threaded tool, but it is a hidden behavioral assumption.
- Autoconf mis-detection here can produce compile failures or subtler ABI mismatches.

## Test/Build Signals
- Build signal is broad: every consumer recompiles through this header.
- Runtime signals show up as I/O behavior, file-opening issues, or missing-prototype crashes on marginal platforms.
- `fixincl -v` and regression fixture generation exercise the header indirectly through all file and pipe operations.
