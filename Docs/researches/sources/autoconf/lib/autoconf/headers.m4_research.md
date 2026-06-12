# Research: sources/autoconf/lib/autoconf/headers.m4

## Purpose
This file is Autoconf’s main header-detection library. It implements generic one-header and many-header probes, defines the default include set shared by other macros, and packages specialized checks for headers whose usability is more complex than mere existence.

## Important APIs/data structures
- `AC_CHECK_HEADER` dispatches between compile-based and deprecated preprocessor-only header checks.
- `_AC_CHECK_HEADER_COMPILE` and `_AC_CHECK_HEADER_PREPROC` build shell helper functions around `AC_COMPILE_IFELSE` and `AC_PREPROC_IFELSE`, caching results in `ac_cv_header_*`.
- `AC_CHECK_HEADERS` and `AC_CHECK_HEADERS_ONCE` scale header checks across lists and accumulate literal one-shot requests for deferred expansion.
- `_AC_HEADERS_EXPANSION(LANG)` flushes the queued `AC_CHECK_HEADERS_ONCE` list for the active language.
- `AC_CHECK_INCLUDES_DEFAULT` and `AC_INCLUDES_DEFAULT` define and inject the standard include block used by generic probes.
- Specialized macros such as `AC_HEADER_DIRENT`, `AC_HEADER_MAJOR`, `AC_HEADER_RESOLV`, `AC_HEADER_STAT`, `AC_CHECK_HEADER_STDBOOL`, `AC_HEADER_SYS_WAIT`, `AC_HEADER_TIME`, and `AC_HEADER_TIOCGWINSZ` layer additional semantic checks and compatibility defines on top of raw header presence.

## Control flow
Simple callers enter through `AC_CHECK_HEADER` or `AC_CHECK_HEADERS`. The former chooses compile-based semantics unless the caller explicitly passes `-` as the include set, in which case it falls back to the deprecated preprocessor-only path and emits a warning. Both routes create or reuse shell helper functions, run the probe, cache the result, and execute caller-provided actions.

`AC_CHECK_HEADERS` has two modes. For literal lists without custom actions it expands into direct single-header checks that define `HAVE_*` symbols. For dynamic or action-heavy cases it loops at configure time and evaluates each header individually. `AC_CHECK_HEADERS_ONCE` takes a different path: it records literals into language-specific queues that `_AC_HEADERS_EXPANSION` later drains in one batch, reducing repeated setup work.

The second half of the file builds on those primitives. `AC_CHECK_INCLUDES_DEFAULT` first seeds the standard include list with portable headers. Specialized macros then perform more semantic probes, such as confirming `dirent.h` defines `DIR`, checking whether `major` support lives in `sys/mkdev.h` or `sys/sysmacros.h`, verifying `stdbool.h` behaves like C99, or validating that `sys/wait.h` and terminal window-size macros are actually usable.

## Dependencies
- Generic language and probe infrastructure from `lang.m4` and other core Autoconf modules, especially `AC_LANG_SOURCE`, `AC_COMPILE_IFELSE`, `AC_PREPROC_IFELSE`, `AC_CACHE_CHECK`, `AS_VAR_*`, and shell-function generation helpers.
- Several specialized checks depend on macros from sibling modules, such as `AC_FUNC_CLOSEDIR_VOID` or declaration/type checks referenced by obsolete compatibility wrappers.
- External behavior depends on the active compiler and preprocessor honoring the generated include snippets.

## Integration points
- Central dependency for many other Autoconf feature tests that need portable include handling.
- Produces `HAVE_*`, `STDC_HEADERS`, `TIME_WITH_SYS_TIME`, `MAJOR_IN_MKDEV`, `MAJOR_IN_SYSMACROS`, `STAT_MACROS_BROKEN`, and similar preprocessor results consumed by generated headers and downstream source code.
- Obsolete macros and aliases preserve compatibility for older `configure.ac` inputs and `autoupdate` workflows.

## Risks
- Header presence is not sufficient on many systems, so compile-based checks are necessary; callers forcing the deprecated preprocessor-only path can get misleading successes.
- `AC_CHECK_HEADERS_ONCE` and `AC_CHECK_INCLUDES_DEFAULT` are tightly coupled through shared knowledge of deferred header expansion; changes on one side can silently break batching.
- Specialized probes bake in historic platform quirks. Regressions here can produce incorrect compatibility defines that affect large amounts of downstream C code.

## Test/build signals
- Positive signals are cached `ac_cv_header_*` results and emitted `HAVE_*`/compatibility defines.
- Batch header expansion and specialized probes succeed only if the compiler can compile the generated snippets with the default include block.
- Warning and failure signals include deprecated-preprocessor warnings, compile failures for semantically broken headers, and mismatches such as unusable `stdbool.h` or missing `DIR` definitions.
