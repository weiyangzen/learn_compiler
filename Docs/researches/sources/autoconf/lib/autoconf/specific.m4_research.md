# Research: sources/autoconf/lib/autoconf/specific.m4

## Purpose
This file collects operating-system and environment specific feature probes that do not fit cleanly into the header, library, type, or generic program buckets. Its main themes are declaration checks, large-file and Year 2038 enablement, restartable syscall and terminal behavior, system-extension defines, and obsolete platform macros.

## Important APIs/data structures
- `AC_DECL_SYS_SIGLIST` checks for the `sys_siglist` declaration via `AC_CHECK_DECLS`.
- `AC_SYS_INTERPRETER` checks whether shell scripts can use `#!`.
- `_AC_SYS_YEAR2038_TEST_CODE`, `_AC_SYS_YEAR2038_OPTIONS`, `_AC_SYS_YEAR2038_PROBE`, `_AC_SYS_YEAR2038_ENABLE`, `AC_SYS_YEAR2038`, and `AC_SYS_YEAR2038_RECOMMENDED` implement large-`time_t` probing and optional enforcement.
- `_AC_SYS_LARGEFILE_TEST_CODE`, `_AC_SYS_LARGEFILE_OPTIONS`, `_AC_SYS_LARGEFILE_PROBE`, and `AC_SYS_LARGEFILE` do the same for large-file support.
- `AC_SYS_LONG_FILE_NAMES`, `AC_SYS_RESTARTABLE_SYSCALLS`, and `AC_SYS_POSIX_TERMIOS` are targeted system capability checks.
- `AC_USE_SYSTEM_EXTENSIONS` is the major integration macro for emitting feature-test defines such as `_GNU_SOURCE`, `_DARWIN_C_SOURCE`, and related knobs.
- A tail section of `AU_DEFUN` wrappers preserves obsolete macros like `AC_AIX`, `AC_MINIX`, `AC_ISC_POSIX`, `AC_XENIX_DIR`, `AC_DYNIX_SEQ`, `AC_IRIX_SUN`, and `AC_SCO_INTL`.

## Control flow
The large-time and large-file logic each follow a similar pattern. A probe macro iterates through a curated list of compile-time options, temporarily adds a candidate define or compiler flag, compiles a semantic test program, records the first working option in a cache variable, and then emits the necessary permanent `AC_DEFINE` or compiler flags.

`AC_SYS_YEAR2038` layers policy on top of detection. It first requires `AC_SYS_LARGEFILE`, because some platforms need both features together, then honors `--disable-year2038` if the user opted out. `AC_SYS_YEAR2038_RECOMMENDED` hardens that flow by failing when support cannot be enabled unless the user explicitly disabled it.

`AC_USE_SYSTEM_EXTENSIONS` runs very early relative to compile/preprocess checks, guards itself with `AC_BEFORE`, probes whether delicate defines like `__EXTENSIONS__` or `_XOPEN_SOURCE` are safe, then emits a broad set of unconditional or conditional system-extension macros. The rest of the file’s smaller checks either compile, link, or run short snippets and define compatibility symbols from the results.

## Dependencies
- Heavy use of core Autoconf compile, link, run, cache, and option-parsing primitives.
- `AC_SYS_YEAR2038` depends on `AC_SYS_LARGEFILE`; several later checks depend on header or canonical-host helpers from sibling modules.
- External behavior depends on compiler support for feature-test macros, libc behavior, filesystem semantics, and sometimes runtime execution ability.

## Integration points
- Generated headers and compile flags consume the emitted `_FILE_OFFSET_BITS`, `_LARGE_FILES`, `_TIME_BITS`, and feature-test macros.
- Projects use `AC_USE_SYSTEM_EXTENSIONS` as a front-loaded compatibility umbrella before other checks.
- Obsolete aliases route old configure inputs into modern functionality while preserving historical entry points.

## Risks
- The option lists for large files and Year 2038 are heuristic and platform-specific; missing a new vendor convention causes silent under-detection.
- Some probes, such as restartable syscalls, use `AC_RUN_IFELSE`, which is sensitive to cross-compiling and runtime environment differences.
- `AC_USE_SYSTEM_EXTENSIONS` deliberately defines many macros at once; incorrect ordering or overly aggressive changes can perturb unrelated headers and later feature checks.

## Test/build signals
- Positive signals include populated cache variables for large-file and Year 2038 options, emitted compatibility defines, and successful compile/run probes.
- `AC_SYS_YEAR2038_RECOMMENDED` and parts of the large-file logic intentionally fail hard when support is required but unavailable.
- `AC_USE_SYSTEM_EXTENSIONS` success is visible indirectly through later header and feature probes becoming available under the enabled extension set.
