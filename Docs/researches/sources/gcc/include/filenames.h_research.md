# Research: sources/gcc/include/filenames.h

## Purpose
This header centralizes path and filename portability rules, especially for DOS/Windows-like filesystems with drive letters, alternate separators, and case-insensitive comparisons. It gives higher-level code a single place to ask "is this absolute?", "does this have a drive spec?", and "how should filenames compare?".

## Important APIs/data structures
The main surface is macro-based: `HAS_DRIVE_SPEC`, `IS_DIR_SEPARATOR`, `IS_ABSOLUTE_PATH`, and their DOS/UNIX helper forms (`HAS_DOS_DRIVE_SPEC`, `IS_UNIX_DIR_SEPARATOR`, etc.). `STRIP_DRIVE_SPEC` removes a leading drive prefix after a positive check. The function API adds `filename_cmp`, `filename_ncmp`, `filename_hash`, `filename_eq`, and `canonical_filename_eq`. `hashval_t` comes from `hashtab.h`.

## Control flow
Compile-time OS detection chooses the behavior model. On DOS-like targets the public macros delegate to drive-aware and backslash-aware helpers and define `HAVE_DOS_BASED_FILE_SYSTEM` and `HAVE_CASE_INSENSITIVE_FILE_SYSTEM` when not already set. On other targets, path handling becomes Unix-style, with an Apple-specific branch that still marks the filesystem as case-insensitive by default.

## Dependencies
The header includes `hashtab.h` for the `hashval_t` type used by `filename_hash`. It also depends on target macros such as `__MSDOS__`, `_WIN32`, `__CYGWIN__`, `__OS2__`, and `__APPLE__`.

## Integration points
This is an infrastructure header for any code doing path normalization, hash-table keys for filenames, or platform-portable path classification. The equality and hash helpers make it suitable for filename-keyed caches or symbol maps where filesystem case rules matter.

## Risks
The Apple branch hardwires case-insensitive behavior, which matches common defaults but not all possible filesystem configurations. `IS_ABSOLUTE_PATH` deliberately treats `d:foo` as absolute-enough for path-prepending logic, which is useful but can surprise callers expecting strict POSIX-style absoluteness. Macro evaluation on expressions with side effects would also be risky because the helpers index into `f` and test `c` multiple times.

## Test/build signals
The strongest signal is platform abstraction via preprocessor branching and hash/equality hooks. Validation should include compile-time coverage for Windows/DOS and Unix branches, runtime checks for separator and drive handling, and hash/equality consistency tests under case-insensitive rules.
