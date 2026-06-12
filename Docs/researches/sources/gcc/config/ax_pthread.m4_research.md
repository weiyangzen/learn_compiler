# Research: sources/gcc/config/ax_pthread.m4

## Purpose
`ax_pthread.m4` is the Autoconf Archive pthread-discovery macro. It determines the compiler, flags, and libraries needed to build POSIX-threaded programs portably.

## Important APIs/data structures
The main macro is `AX_PTHREAD`, with alias `ACX_PTHREAD`. Important outputs are `PTHREAD_LIBS`, `PTHREAD_CFLAGS`, `PTHREAD_CC`, and related definitions such as `PTHREAD_CREATE_JOINABLE` or `HAVE_PTHREAD_PRIO_INHERIT`. Internal state includes `ax_pthread_flags`, `ax_pthread_ok`, host-specific feature-test macros, and cache entries about Clang behavior.

## Control flow
The macro first honors user-provided pthread variables and tests whether they already work. It then builds an ordered list of candidate flags and libraries, adjusting that list for host OS quirks and for GCC or Clang. It repeatedly compiles and links against `pthread_join` and other indicators, while also checking whether feature-test macros like `_REENTRANT` are enabled and whether special compiler wrappers such as `cc_r` are needed. On success it exports the winning flags; otherwise it runs the caller's failure action.

## Dependencies
It depends on canonical host information, C compiler/linker tests, `sed`, and the presence of platform pthread variants.

## Integration points
The macro is typically expanded before building threaded runtime libraries or tools and its outputs are consumed directly in compile and link command lines.

## Risks
Pthread discovery is notoriously platform-specific. Ordering of candidate flags matters, system libc stubs can yield false positives, and Clang/GCC compatibility nuances can invalidate historical assumptions.

## Test/build signals
Signals include configure log messages for `pthread_join`, populated `PTHREAD_*` variables, and successful threaded test builds or runtime library configuration that follows.
