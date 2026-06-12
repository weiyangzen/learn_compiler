# Research: sources/autoconf/lib/autoconf/functions.m4

## Purpose

This file is Autoconf's function-detection library. It provides the generic macros used to test whether functions exist, whether they need replacement implementations, and whether specific libc or kernel interfaces are usable rather than merely present. It also houses a large catalogue of higher-level `AC_FUNC_*` probes for historically tricky APIs like `mmap`, `mktime`, `fork`, `malloc`, `strtod`, and `fnmatch`.

## Important APIs and data structures

The foundational public APIs are `AC_CHECK_FUNC`, `AC_CHECK_FUNCS`, `AC_CHECK_FUNCS_ONCE`, `AC_REPLACE_FUNCS`, and `AC_TRY_LINK_FUNC`. These macros drive straightforward link-time existence checks and optional `HAVE_*` defines. The file then layers on many public specialization macros, including `AC_FUNC_ALLOCA`, `AC_FUNC_CHOWN`, `AC_FUNC_CLOSEDIR_VOID`, `AC_FUNC_ERROR_AT_LINE`, `AC_FUNC_FNMATCH`, `AC_REPLACE_FNMATCH`, `AC_FUNC_FSEEKO`, `AC_FUNC_GETGROUPS`, `AC_FUNC_GETLOADAVG`, `AC_FUNC_LSTAT_FOLLOWS_SLASHED_SYMLINK`, `AC_FUNC_MALLOC`, `AC_FUNC_MEMCMP`, `AC_FUNC_MKTIME`, `AC_FUNC_MMAP`, `AC_FUNC_OBSTACK`, `AC_FUNC_REALLOC`, `AC_FUNC_SELECT_ARGTYPES`, `AC_FUNC_STAT`, `AC_FUNC_STRTOD`, `AC_FUNC_STRERROR_R`, `AC_FUNC_STRNLEN`, `AC_FUNC_STRCOLL`, `AC_FUNC_FORK`, `AC_FUNC_VPRINTF`, and `AC_FUNC_WAIT3`.

Internal data flow centers around cache variables like `ac_cv_func_<name>`, autoheader templates like `HAVE_<NAME>`, and replacement-object accumulation through `AC_LIBOBJ`. Helpers such as `_AC_CHECK_FUNC_BODY`, `_AC_CHECK_FUNC_FN`, `_AC_CHECK_FUNCS_ONE_S`, `_AC_CHECK_FUNC_ONCE`, `_AC_FUNCS_EXPANSION`, `_AC_REPLACE_FUNC_L`, and `_AC_FUNC_*` subroutines let Autoconf share shell functions and one-shot expansion logic across many checks.

## Control flow

The generic path begins with `AC_CHECK_FUNC` and `AC_CHECK_FUNCS`. These create or reuse a per-language shell helper, link a trivial call site such as `AC_LANG_FUNC_LINK_TRY(function)`, store the result in a cache variable, and then optionally define `HAVE_FUNCTION` or run user-provided actions. `AC_CHECK_FUNCS_ONCE` postpones multiple checks into a per-language list collected in `INIT_PREPARE`, then expands into a loop in generated shell code so the configure script performs each check only once even if required by multiple macros.

Replacement logic follows the same existence path but adds `AC_LIBOBJ` when a function is absent or known broken. This is the pattern behind `AC_REPLACE_FUNCS` and many specialized probes. The specialized `AC_FUNC_*` macros usually follow one of three strategies: compile-time signature checks, link-time availability checks, or full runtime validation with `AC_RUN_IFELSE`. For example, `AC_FUNC_FSEEKO` compiles against candidate declarations, `AC_FUNC_STRERROR_R` verifies return type, `AC_FUNC_MALLOC` and `AC_FUNC_REALLOC` run behavioral tests for zero-sized allocations, and `AC_FUNC_MKTIME` and `AC_FUNC_MMAP` run large stress programs that exercise known historical bugs.

Several macros combine existence checks with platform heuristics for cross-compiling. `AC_FUNC_CHOWN`, `AC_FUNC_LSTAT_FOLLOWS_SLASHED_SYMLINK`, `AC_FUNC_STRCOLL`, `AC_FUNC_MALLOC`, `AC_FUNC_REALLOC`, and `AC_FUNC_STRNLEN` all include host-based guesses when runtime tests cannot execute. More involved replacements like `fnmatch`, `getloadavg`, `alloca`, `lstat`, `stat`, `mktime`, `strtod`, and `strnlen` also declare source dependencies and supplemental headers so the generated build can compile replacement objects.

## Dependencies

This file depends on Autoconf core primitives from `general.m4` and language support macros from elsewhere in the Autoconf tree. It uses `AC_CACHE_CHECK`, `AC_LINK_IFELSE`, `AC_COMPILE_IFELSE`, `AC_RUN_IFELSE`, `AC_LANG_PROGRAM`, `AC_LANG_SOURCE`, `AC_DEFINE`, `AC_DEFINE_UNQUOTED`, `AC_CHECK_HEADERS[_ONCE]`, `AC_CHECK_FUNCS[_ONCE]`, `AC_CHECK_DECLS_ONCE`, `AC_SEARCH_LIBS`, `AC_CHECK_LIB`, `AC_LIBOBJ`, `AC_LIBSOURCE`, `AC_LIBSOURCES`, `AC_REQUIRE`, `AC_REQUIRE_SHELL_FN`, `AC_CANONICAL_HOST`, and many `AS_*` shell helpers.

Individual probes also depend on replacement sources that live under the configured libobj directory, such as `alloca.c`, `error.c`, `fnmatch.c`, `getloadavg.c`, `lstat.c`, `mktime.c`, `malloc.c`, `memcmp.c`, `obstack.c`, `realloc.c`, `stat.c`, `strtod.c`, and `strnlen.c`. The runtime checks assume a native build machine with access to common C library headers, filesystem operations, process control, and signal behavior.

## Integration points

This file is the bridge between configure-time feature discovery and later fallback compilation. The generic `AC_CHECK_FUNC[S]` family feeds `confdefs.h` with `HAVE_*` symbols and can short-circuit optional code paths in user projects. The replacement-oriented macros feed `LIBOBJS`, `LTLIBOBJS`, and sometimes extra link variables like `POW_LIB`, `GETGROUPS_LIB`, `GETLOADAVG_LIBS`, `KMEM_GROUP`, and `NEED_SETGID`.

It also integrates with autoheader through `AH_TEMPLATE` and through emitted define descriptions. Projects using gnulib-style portability layers rely on these macros to decide whether to compile replacement sources, install substitute headers, or rename system functions to `rpl_*` variants. `AC_FUNC_FNMATCH_GNU` and `AC_REPLACE_FNMATCH` are good examples: they can trigger both a replacement object and a configured link from `fnmatch.h` to `fnmatch_.h`.

## Risks

A major risk in this file is the gap between symbol existence and semantic correctness. Many historical libc functions exist but behave incorrectly, so the file contains large runtime probes to catch edge cases. If those tests are wrong, skipped, or guessed during cross-compilation, the generated build can silently trust broken host functionality or unnecessarily compile replacements.

Cross-compilation is the sharpest edge. Many macros fall back to conservative or host-pattern-based guesses because behavior cannot be executed. That is practical but not authoritative. Host-pattern maintenance is therefore part of correctness. Another risk is that replacement logic often assumes certain support files are present in the libobj directory; if the source tree is incomplete or misconfigured, `configure` can choose a replacement that later fails at build time.

Some probes are intentionally invasive: they create files, symlinks, subprocesses, and temporary executables, and they may rely on timing, signals, locales, time zones, or `/dev/kmem`-related inspection. Those assumptions are historically grounded but make the macros sensitive to sandboxed, non-POSIX, or unusually locked-down environments.

## Test and build signals

This file is one of the main producers of `config.log` evidence and `confdefs.h` feature symbols. Generic checks emit `checking for <func>` lines and cache keys like `ac_cv_func_malloc_0_nonnull`. Specialized checks emit either `HAVE_*` definitions, replacement renames like `#define malloc rpl_malloc`, or compatibility markers such as `CLOSEDIR_VOID`, `GETPGRP_VOID`, `HAVE_WORKING_FORK`, `STRERROR_R_CHAR_P`, `LSTAT_FOLLOWS_SLASHED_SYMLINK`, and `GETLOADAVG_PRIVILEGED`.

Build outputs are shaped through `AC_LIBOBJ` and `AC_SUBST`. When a test fails, the generated build is instructed to compile replacement objects or add libraries like `-lm`, `-lkvm`, `-lutil`, `-lintl`, or `-lbsd`. From a research perspective, a configure transcript using this file tells you not just whether a function name resolves, but whether Autoconf trusts the platform implementation enough to expose it directly.
