## `sources/binutils-gdb/libiberty/acinclude.m4`
- Purpose: local Autoconf macro definitions for libiberty feature probes and fallback selection.
- Important macros:
  - `libiberty_AC_FUNC_STRNCMP`: runtime-tests whether `strncmp` overreads; if broken, adds replacement object via `AC_LIBOBJ([strncmp])`.
  - `libiberty_AC_DECLARE_ERRNO`: checks whether `errno` still needs an explicit declaration even with `<errno.h>`, defining `NEED_DECLARATION_ERRNO`.
  - `libiberty_NEED_DECLARATION(func)`: generic undeclared-function probe; emits `NEED_DECLARATION_<FUNC>`.
  - `libiberty_AC_FUNC_C_ALLOCA`: computes `CRAY_STACKSEG_END` and `STACK_DIRECTION` metadata needed by `alloca.c`.
- Dependencies/configuration: relies on Autoconf cache/probe machinery and `GCC_AC_FUNC_MMAP`; runtime probes include `mmap`, `/dev/zero`, and stack-growth tests.
- Integration role: drives whether libiberty compiles compatibility sources and what preprocessor constants end up in generated `config.h`.
- Risks:
  - `AC_TRY_RUN` probes degrade under cross-compilation; `strncmp` defaults to “working” and stack direction defaults to `0`.
  - `strncmp` probe assumes `mmap`/`/dev/zero` behavior that may vary by host.
- Study notes: this file explains why some fallback C sources exist even when libc nominally provides the function.

## `sources/binutils-gdb/libiberty/aclocal.m4`
- Purpose: generated aclocal aggregator for libiberty’s M4 macro set.
- Important content:
  - Compatibility shim for `AC_CONFIG_MACRO_DIRS`.
  - `m4_include(...)` entries for shared config macros plus local `acinclude.m4`.
- Dependencies/configuration: pulls macro definitions from `../config/*.m4` and local `acinclude.m4`.
- Integration role: feeds `autoconf`/`configure.ac`; effectively defines the macro search surface for libiberty configuration.
- Risks: generated file tied to `aclocal 1.15.1`; manual edits are likely overwritten.
- Study notes: useful as the index of configuration-time dependencies, not as logic itself.

## `sources/binutils-gdb/libiberty/alloca.c`
- Purpose: portable heap-backed implementation of `alloca` semantics via `C_alloca`, reclaiming allocations when later calls detect stack unwinding.
- Important symbols:
  - `C_alloca(size_t)`: main allocator.
  - `find_stack_direction()`, `STACK_DIRECTION`, `STACK_DIR`: determine stack growth.
  - `header`, `last_alloca_header`: linked list of active allocations keyed by stack depth.
  - `ADDRESS_FUNCTION`: normal address metric or Cray-specific linearization through `i00afunc`.
  - Globals `libiberty_optr`, `libiberty_nptr`, `libiberty_len`: exported for `ASTRDUP` support.
- Dependencies/configuration: uses `config.h`, `libiberty.h`, `XNEWVEC`, `free`, `abort`; compile-time behavior depends on `STACK_DIRECTION`, `CRAY`, and `CRAY_STACKSEG_END` from configure.
- Integration role: fallback implementation when native/compiler `alloca` is unavailable or unwanted; configuration macros in `acinclude.m4`/`config.in` exist largely to support this file.
- Risks:
  - Not thread-safe: global `last_alloca_header` and runtime `stack_dir`.
  - Semantics are approximate: memory is reclaimed on later `C_alloca` calls, not exactly at scope exit.
  - Cray paths are highly platform-specific and assume legacy ABI/layout knowledge.
  - Aborts on allocation failure.
- Study notes: this is compatibility infrastructure, not a true stack allocator; callers must tolerate deferred reclamation.

## `sources/binutils-gdb/libiberty/argv.c`
- Purpose: argument-vector utilities plus response-file expansion.
- Important symbols:
  - `dupargv`, `freeargv`, `countargv`: copy/free/count `argv` arrays.
  - `buildargv`: parses shell-like whitespace/quote/backslash syntax into `argv`.
  - `writeargv`: emits escaped arguments, one per line.
  - `expandargv`: replaces `@file` arguments with parsed contents of response files, recursively.
  - `consume_whitespace`: internal scanner helper.
- Dependencies/configuration: uses `xmalloc`, `xrealloc`, `xstrdup`, `xexit`, `safe-ctype` character macros, `stat`, `fopen`/`fread`, `memmove`/`memcpy`.
- Integration role: shared CLI infrastructure for tools that need portable argument parsing and `@response-file` support.
- Risks:
  - `buildargv` documentation says empty input yields one empty argument, but visible logic returns an empty vector (`argv[0] = NULL`).
  - Quote/backslash rules are shell-like but not a full shell grammar.
  - `expandargv` silently skips unreadable `@file`s; only directory or recursion-limit cases hard-fail.
  - Recursion limit is fixed at `2000`.
- Study notes: `expandargv` duplicates the original `argv` lazily only when the first expansion occurs.

## `sources/binutils-gdb/libiberty/asprintf.c`
- Purpose: `asprintf` wrapper implemented in terms of `vasprintf`.
- Important symbols: `asprintf(char **buf, const char *fmt, ...)`.
- Dependencies/configuration: requires `vasprintf`; includes `libiberty.h`, `ansidecl.h`, and `<stdarg.h>`.
- Integration role: compatibility layer for hosts lacking libc `asprintf`, assuming `vasprintf` is available from libc or libiberty elsewhere.
- Risks: correctness fully depends on the visible `vasprintf` contract; this file adds no fallback logic beyond varargs forwarding.
- Study notes: minimal wrapper; configuration should decide whether this object is needed.

## `sources/binutils-gdb/libiberty/atexit.c`
- Purpose: fallback `atexit` implemented through `on_exit` on hosts that lack `atexit`.
- Important symbols: `atexit(void (*f)(void))`, gated by `#ifdef HAVE_ON_EXIT`.
- Dependencies/configuration: depends on generated `config.h` and system `on_exit`.
- Integration role: compatibility shim selected only on platforms with `on_exit` and without usable native `atexit`.
- Risks:
  - Cast/ABI assumptions are implicit: `on_exit` normally expects a different callback signature.
  - File emits nothing unless `HAVE_ON_EXIT` is set.
- Study notes: intentionally tiny, but portability hinges on legacy libc behavior.

## `sources/binutils-gdb/libiberty/basename.c`
- Purpose: portable `basename` returning a pointer into the input path.
- Important symbols:
  - `basename(const char *name)`.
  - `IS_DIR_SEPARATOR`, `DIR_SEPARATOR`, optional `DIR_SEPARATOR_2`.
  - DOS-family handling via `HAVE_DOS_BASED_FILE_SYSTEM`.
- Dependencies/configuration: uses `safe-ctype` for `ISALPHA`; behavior varies with host filesystem macros.
- Integration role: libc compatibility replacement for path splitting across Unix and DOS-like systems.
- Risks:
  - Returns pointer into original string, not an allocated copy.
  - Comment explicitly says behavior is undefined if path ends with a separator; code would return the terminating empty component.
- Study notes: Windows drive prefixes are skipped before scanning.

## `sources/binutils-gdb/libiberty/bcmp.c`
- Purpose: compatibility implementation of `bcmp` using `memcmp`.
- Important symbols: `bcmp(const void *s1, const void *s2, size_t count)`.
- Dependencies/configuration: depends only on `memcmp`.
- Integration role: supplies deprecated BSD API where libc lacks it.
- Risks: inherits `memcmp` behavior; return value is merely zero/nonzero, not ordering.
- Study notes: effectively a trivial alias.

## `sources/binutils-gdb/libiberty/bcopy.c`
- Purpose: compatibility implementation of overlap-safe `bcopy`.
- Important symbols: `bcopy(const void *src, void *dest, size_t len)`.
- Dependencies/configuration: none beyond `<stddef.h>`.
- Integration role: fallback for deprecated BSD byte-copy API.
- Risks:
  - Manual overlap handling is correct in intent, but arithmetic uses `(len - 1)` before the loop; `len == 0` makes those pointers formally point before the object even though loop body will not execute.
- Study notes: this is basically a hand-written `memmove`.

## `sources/binutils-gdb/libiberty/bsearch.c`
- Purpose: compatibility `bsearch` implementation.
- Important symbols: `bsearch(key, base, nmemb, size, compar)`.
- Dependencies/configuration: includes `config.h`, `ansidecl.h`; uses caller comparator.
- Integration role: libc replacement when host lacks `bsearch`.
- Risks:
  - Local variable `lim` is `int` while input `nmemb` is `size_t`; large arrays can truncate on platforms where `size_t` exceeds `int`.
- Study notes: classic Berkeley implementation; right-half step decrements `lim` before the loop shift.

## `sources/binutils-gdb/libiberty/bsearch_r.c`
- Purpose: reentrant/context-carrying binary search variant.
- Important symbols: `bsearch_r(..., int (*compar)(const void *, const void *, void *), void *arg)`.
- Dependencies/configuration: same structure as `bsearch.c`, with comparator context.
- Integration role: provides a nonstandard but useful search helper independent of libc flavor.
- Risks:
  - Same `size_t` to `int` truncation issue via `lim`.
  - `bsearch_r` signatures differ across ecosystems; callers must match this exact comparator order and extra-arg placement.
- Study notes: algorithm is identical to `bsearch.c` except for threaded `arg`.

## `sources/binutils-gdb/libiberty/bzero.c`
- Purpose: compatibility `bzero` implemented via `memset`.
- Important symbols: `bzero(void *to, size_t count)`.
- Dependencies/configuration: depends on `memset`.
- Integration role: deprecated BSD API fallback.
- Risks: none beyond normal `memset` expectations.
- Study notes: another thin alias layer.

## `sources/binutils-gdb/libiberty/calloc.c`
- Purpose: fallback `calloc` implemented with `malloc` plus `bzero`.
- Important symbols: `calloc(size_t nelem, size_t elsize)`.
- Dependencies/configuration: depends on externally declared `malloc` and local `bzero`.
- Integration role: replacement when libc lacks `calloc`.
- Risks:
  - No overflow check on `nelem * elsize`; undersized allocation is possible on overflow.
  - Zero-size requests are normalized to `1 * 1`, which is compatible with some but not all libc behaviors.
- Study notes: very old-style portability code with explicit prototype comments for wide-pointer systems.

## `sources/binutils-gdb/libiberty/choose-temp.c`
- Purpose: legacy helper that manufactures a temporary filename prefix/path.
- Important symbols:
  - `choose_temp_base()`.
  - `TEMP_FILE` / `TEMP_FILE_LEN`.
- Dependencies/configuration: depends on `choose_tmpdir()`, `XNEWVEC`, `mktemp`, and `abort`.
- Integration role: backward-compat utility layered atop a temp-directory chooser elsewhere in libiberty.
- Risks:
  - Uses `mktemp`, which is historically unsafe due to race conditions.
  - Aborts if `mktemp` fails rather than returning an error.
- Study notes: comment already marks it as backward-compatibility only and not recommended.

## `sources/binutils-gdb/libiberty/clock.c`
- Purpose: compatibility `clock()` returning approximate CPU time in microseconds.
- Important symbols:
  - `clock(void)` returning `long`.
  - `GNU_HZ` macro derived from `_SC_CLK_TCK`, `HZ`, or `CLOCKS_PER_SEC`.
- Dependencies/configuration:
  - Preferred backend: `getrusage`.
  - Fallbacks: `times`, VMS-specific `times`, else `0`.
  - Controlled by `HAVE_GETRUSAGE`, `HAVE_TIMES`, `VMS`, and header probes.
- Integration role: fills in missing/unsuitable libc `clock` on older systems.
- Risks:
  - Return type is `long`, not `clock_t`.
  - Unit is effectively microseconds in all visible branches, which may not match callers expecting libc `clock()` semantics exactly.
  - No error checking on `getrusage`/`times`.
- Study notes: this is a portability approximation, not a precise standards-conforming timing layer.

## `sources/binutils-gdb/libiberty/concat.c`
- Purpose: variadic string concatenation helpers, including in-place buffer filling and reallocating rebuilds.
- Important symbols:
  - Internal helpers `vconcat_length`, `vconcat_copy`.
  - Public `concat_length`, `concat_copy`, `concat_copy2`, `concat`, `reconcat`.
  - Global `libiberty_concat_ptr` used by `concat_copy2`.
- Dependencies/configuration: uses `XNEWVEC`, `free`, `strlen`, `memcpy`, varargs, optional `config.h`.
- Integration role: central convenience API for building strings without repeated manual sizing/copying.
- Risks:
  - `concat_copy2` relies on global writable destination pointer; not thread-safe and easy to misuse.
  - Length accumulation uses `unsigned long`; overflow is unchecked.
  - `reconcat` frees `optr` after copy, so overlapping source arguments that reference `optr` are only safe because free occurs after `vconcat_copy`.
- Study notes: API assumes the varargs list is terminated by a null pointer; empty strings contribute zero length but are copied normally.

## `sources/binutils-gdb/libiberty/config.in`
- Purpose: `autoheader` template for generated `config.h`.
- Important configuration surface:
  - Feature presence macros (`HAVE_*`) for libc functions/headers.
  - Declaration-availability macros (`HAVE_DECL_*`, `NEED_DECLARATION_*`).
  - ABI/platform properties (`SIZEOF_*`, `WORDS_BIGENDIAN`, `intptr_t`, `uintptr_t`, `STACK_DIRECTION`).
  - Portability toggles for large files and feature-test macros (`_GNU_SOURCE`, `_FILE_OFFSET_BITS`, etc.).
  - Cray/alloca support macro `CRAY_STACKSEG_END`.
- Dependencies/configuration: populated by `configure` using macros from `acinclude.m4`, `aclocal.m4`, and included shared M4 files.
- Integration role: compile-time contract for nearly every libiberty source file in this subset; determines whether compatibility sources are compiled and how they behave.
- Risks:
  - Template only; values are unresolved until configure generates `config.h`.
  - Many replacement functions depend on the accuracy of these probes, especially declaration checks and `STACK_DIRECTION`.
- Study notes: best used as the inventory of portability decisions libiberty expects configure to make.
