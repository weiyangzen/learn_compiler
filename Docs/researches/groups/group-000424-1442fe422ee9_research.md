## `sources/binutils-gdb/gnulib/import/m4/strings_h.m4`
Defines Autoconf setup for gnulib’s `<strings.h>` wrapper. `gl_STRINGS_H` checks header presence, exports `HAVE_STRINGS_H`, and primes poisoning metadata for `ffs`, `strcasecmp`, and `strncasecmp`; `gl_STRINGS_H_DEFAULTS` seeds `HAVE_FFS`, `HAVE_STRCASECMP`, and `HAVE_DECL_STRNCASECMP`. Integration depends on gnulib header-check and module-indicator machinery; notable study point is the Minix include-order workaround and the split between `*_DEFAULTS`, `*_REQUIRE_DEFAULTS`, and module-indicator macros.

## `sources/binutils-gdb/gnulib/import/m4/strnlen.m4`
Configures whether gnulib should trust or replace `strnlen`. `gl_FUNC_STRNLEN` requires string defaults and system extensions, checks declaration visibility, invokes `AC_FUNC_STRNLEN` with `AC_LIBOBJ` temporarily neutralized, and sets `REPLACE_STRNLEN` only when the platform implementation is present but broken. Dependency-wise it is a thin adapter around Autoconf’s stock probe; the main risk is understanding that declaration absence and behavioral failure are treated separately.

## `sources/binutils-gdb/gnulib/import/m4/strstr.m4`
Implements correctness and performance probes for `strstr`. `gl_FUNC_STRSTR_SIMPLE` can force replacement if `memchr` is replaced or if runtime tests/heuristics detect known glibc and Cygwin bugs; `gl_FUNC_STRSTR` adds a linear-time test using alarm-bounded execution and million-byte inputs. This macro is deeply cross-platform and cross-compilation-sensitive, with several guess paths, so the main study note is how gnulib encodes “known good” libc/version/architecture combinations when it cannot run tests.

## `sources/binutils-gdb/gnulib/import/m4/strtok_r.m4`
Checks for `strtok_r` presence, declaration, and a specific glibc 2.7 optimizer-triggered crash. `gl_FUNC_STRTOK_R` sets `HAVE_STRTOK_R`, may set `UNDEFINE_STRTOK_R` instead of full replacement because the bug is in a macro/header expansion rather than libc code, and tracks `HAVE_DECL_STRTOK_R`. Integration depends on `AC_C_RESTRICT`, host canonicalization, and runtime probing; the interesting detail is gnulib’s choice to undefine the macro wrapper rather than replace the function.

## `sources/binutils-gdb/gnulib/import/m4/sys_random_h.m4`
Configures a gnulib override for `<sys/random.h>`. `gl_SYS_RANDOM_H` always routes through gnulib for POSIX-check support, exports `HAVE_SYS_RANDOM_H`, propagates visibility into unistd-related defaults, and prepares poisoning metadata for `getrandom`; defaults initialize `HAVE_GETRANDOM` and `REPLACE_GETRANDOM`. Study note: the wrapper exists even when the native header is present, and the include probe accounts for platforms that need extra headers before `<sys/random.h>`.

## `sources/binutils-gdb/gnulib/import/m4/sys_select_h.m4`
Builds the portability wrapper for `<sys/select.h>`. It tests whether the header is self-contained, whether `struct timeval` is usable, and whether `FD_ZERO` drags undeclared `memset`/`bzero`; then it exports `HAVE_SYS_SELECT_H`, wires Winsock prerequisites, and seeds `HAVE_PSELECT`, `REPLACE_PSELECT`, and `REPLACE_SELECT`. The main risk is the hidden dependency web around `sys/types.h`, `sys/time.h`, and Windows socket headers.

## `sources/binutils-gdb/gnulib/import/m4/sys_socket_h.m4`
Handles `<sys/socket.h>` portability and ABI shape. `gl_SYS_SOCKET_H` adds OSF/1’s `_POSIX_PII_SOCKET`, checks header self-containment and `SHUT_*` macros, probes `sockaddr_storage`, `sa_family_t`, and `ss_family`, and can request generated wrapper headers via `GL_GENERATE_SYS_SOCKET_H`; helper macros also discover `winsock2.h` and `ws2tcpip.h`. This file is central for socket ABI normalization, and the key study area is how gnulib collapses Unix and Winsock capabilities into substituted `HAVE_*` state.

## `sources/binutils-gdb/gnulib/import/m4/sys_stat_h.m4`
Provides the configure-time side of a GNU-like `<sys/stat.h>`. It checks stat macro quality, ensures `mode_t`, optionally enables Windows timestamp and 64-bit `st_size` handling, defines `nlink_t` when missing, and seeds a large matrix of `HAVE_*`/`REPLACE_*` values for stat-family APIs. Integration touches large-file and Windows-specific macros; study focus should be on how header replacement and per-function replacement flags are separated.

## `sources/binutils-gdb/gnulib/import/m4/sys_time_h.m4`
Configures gnulib’s `<sys/time.h>` wrapper. It checks native header presence, probes `struct timeval` existence and whether `tv_sec` is wide enough relative to `time_t`, then exports `HAVE_SYS_TIME_H`, `HAVE_STRUCT_TIMEVAL`, `REPLACE_GETTIMEOFDAY`, and `REPLACE_STRUCT_TIMEVAL`. The interesting portability risk is Windows, where `timeval` may only come from `<winsock2.h>` and may be too narrow even when present.

## `sources/binutils-gdb/gnulib/import/m4/sys_types_h.m4`
Sets up `<sys/types.h>` handling plus a compatibility override for `AC_HEADER_MAJOR`. `gl_SYS_TYPES_H` defines `_USE_STD_STAT` on VMS, ensures `pid_t`, `mode_t`, `off_t`, and optional Windows inode/stat types are handled, while the local `AC_HEADER_MAJOR` redefinition patches broken Autoconf quoting/behavior in older releases. Study note: this file is mostly about foundational typedef normalization, not function replacement.

## `sources/binutils-gdb/gnulib/import/m4/sys_uio_h.m4`
Minimal wrapper configuration for `<sys/uio.h>`. `gl_SYS_UIO_H` always routes through gnulib’s header override path for POSIX-check and exports only `HAVE_SYS_UIO_H`; defaults and module-indicator scaffolding are effectively placeholders. Integration role is low-level but important because the generated header can still inject warnings or replacements elsewhere.

## `sources/binutils-gdb/gnulib/import/m4/sys_wait_h.m4`
Configures the `<sys/wait.h>` wrapper. It ensures `pid_t`, routes includes through gnulib, and prepares poisoning metadata for `waitpid`; defaults are intentionally sparse because behavior is assumed GNU-like unless another module overrides it. Study note: this is a typical “header wrapper plus warn-on-use” macro with almost no direct feature probing.

## `sources/binutils-gdb/gnulib/import/m4/tempname.m4`
Very small module hook for `__gen_tempname` support. `gl_FUNC_GEN_TEMPNAME` just pulls in `gl_PREREQ_TEMPNAME`, which is currently empty, so the file mainly exists to give the tempname implementation a stable configure entry point. Integration risk is low; the main note is that the actual behavior lives elsewhere.

## `sources/binutils-gdb/gnulib/import/m4/threadlib.m4`
This is the main gnulib threading policy engine. It defines early CPP flag adjustments (`gl_ANYTHREADLIB_EARLY`), weak-symbol probing (`gl_WEAK_SYMBOLS`), POSIX thread discovery (`gl_PTHREADLIB_BODY`), ISO C thread discovery (`gl_STDTHREADLIB_BODY`), and user-selectable thread backend resolution (`gl_THREADLIB_BODY`) that emits `USE_POSIX_THREADS`, `USE_ISOC_THREADS`, `USE_ISOC_AND_POSIX_THREADS`, or `USE_WINDOWS_THREADS` plus `LIBTHREAD`/`LIBMULTITHREAD` variants. Risks are high because behavior depends on host heuristics, weak symbol semantics, static linking, and subtle libc/libpthread splits; this file is worth studying as the configure-time ABI and linkage contract for all multithreaded gnulib code.

## `sources/binutils-gdb/gnulib/import/m4/time_h.m4`
Configures the gnulib `<time.h>` replacement template. It checks for `TIME_UTC`, runs `gl_CHECK_TYPE_STRUCT_TIMESPEC` to locate `struct timespec` across multiple headers, and seeds many `HAVE_*`/`REPLACE_*` variables for time functions, with several defaults intentionally tied to `GNULIB_PORTCHECK`. Integration note: this file couples header generation with portability warning policy, and it explicitly avoids a hard dependency on the `sys_time` module.

## `sources/binutils-gdb/gnulib/import/m4/time_r.m4`
Probes reentrant time functions, mainly `localtime_r`. `gl_TIME_R` forces system extensions, checks declaration visibility with MinGW header-order workarounds, verifies function existence and POSIX-compatible signature, and separately detects the MinGW “inline-only” case that forces replacement. The key study point is gnulib’s distinction among declaration availability, callable symbol availability, and exact function-pointer type compatibility.

## `sources/binutils-gdb/gnulib/import/m4/unistd-safer.m4`
A minimal configure hook for safer unistd wrappers. `gl_UNISTD_SAFER` only runs `AC_CHECK_FUNCS_ONCE([pipe])`, so its role is to prime later code that depends on pipe availability. The file is small but relevant because gnulib often layers “safer” wrappers over ordinary libc calls only when presence has been established.

## `sources/binutils-gdb/gnulib/import/m4/unistd_h.m4`
Large configure driver for the gnulib `<unistd.h>` wrapper. It checks header presence, ensures `pid_t` and `off_t` handling, prepares poison/warn metadata for a wide range of POSIX APIs, checks `execvpe` declaration visibility, and seeds an extensive matrix of `HAVE_*`, `HAVE_DECL_*`, `REPLACE_*`, and Windows-interop flags. This file is a central portability hub; study it as the contract that generated `unistd.h` uses to expose, hide, or redirect APIs.

## `sources/binutils-gdb/gnulib/import/m4/vararrays.m4`
Provides an Autoconf-side VLA capability test for Autoconf versions before 2.70. `AC_C_VARARRAYS` first honors `__STDC_NO_VLA__`, then compiles a nontrivial VLA example designed to catch historical GCC bugs, and defines either `HAVE_C_VARARRAYS` or `__STDC_NO_VLA__`. The main risk is compiler-specific corner behavior; the test intentionally exercises more than a trivial VLA declaration.

## `sources/binutils-gdb/gnulib/import/m4/visibility.m4`
Detects support for `-fvisibility=hidden` and simple GCC/clang visibility attributes. `gl_VISIBILITY` first checks whether `-Werror` is usable with the existing flags, then compiles a sample using hidden/default visibility on functions and variables, finally exporting `CFLAG_VISIBILITY`, `HAVE_VISIBILITY`, and a preprocessor definition. Integration role is ABI-related: this macro controls symbol export discipline for shared-library builds.

## `sources/binutils-gdb/gnulib/import/m4/warn-on-use.m4`
Implements the poisoning preflight used by many wrapper headers. `gl_WARN_ON_USE_PREPARE` only activates under `gl_POSIXCHECK`; for each symbol it tests whether a raw declaration still exists after `#undef`, defines `HAVE_RAW_DECL_*`, and short-circuits later declaration checks by seeding `ac_cv_have_decl_*`. Study note: this is the backbone for gnulib’s compile-time portability warnings, and it works by detecting declaration visibility rather than function existence.

## `sources/binutils-gdb/gnulib/import/m4/wchar_h.m4`
Configures the gnulib `<wchar.h>` replacement. It checks header presence, `wint_t`, prerequisites for possible `wint_t` override, raw declaration poisoning for many wide-character APIs, `restrict` support, and declaration visibility for `wcsdup`; `gl_WCHAR_H_INLINE_OK` also hard-fails on the old glibc/gcc inline bug. Risks are both ABI and build-breaking: this file can abort configuration on known header/compiler incompatibility.

## `sources/binutils-gdb/gnulib/import/m4/wchar_t.m4`
Simple probe for whether `<stddef.h>` provides `wchar_t`. `gt_TYPE_WCHAR_T` compiles a tiny test and defines `HAVE_WCHAR_T` on success. Its integration role is foundational for wide-character modules; there is little policy here beyond presence detection.

## `sources/binutils-gdb/gnulib/import/m4/wctype_h.m4`
Configures the gnulib `<wctype.h>` wrapper and related replacements. It checks `iswcntrl`, `wint_t`, header presence, runtime correctness of classification functions, `towlower`, `wctype_t`, and `wctrans_t`, and exports replacement flags like `REPLACE_ISWCNTRL` and `REPLACE_TOWLOWER`. Study focus should be on how gnulib derives broader header replacement decisions from a single representative classifier and from `GNULIBHEADERS_OVERRIDE_WINT_T`.

## `sources/binutils-gdb/gnulib/import/m4/wint_t.m4`
Detects `wint_t` and whether gnulib headers must override it. `gt_TYPE_WINT_T` checks presence, then verifies that `sizeof (wint_t) >= sizeof (int)` to decide `GNULIBHEADERS_OVERRIDE_WINT_T`; `gl_TYPE_WINT_T_PREREQ` separately checks for `<crtdefs.h>`. This is ABI-sensitive because it influences both `<wchar.h>` and `<wctype.h>` type exposure.

## `sources/binutils-gdb/gnulib/import/m4/wmemchr.m4`
Configures `wmemchr` availability without relying on `AC_CHECK_FUNCS`, specifically to handle MSVC inline definitions. `gl_FUNC_WMEMCHR` link-tests a call expression and clears `HAVE_WMEMCHR` if unavailable. The study note is that gnulib often prefers link tests over symbol checks when headers may provide only inline implementations.

## `sources/binutils-gdb/gnulib/import/m4/wmempcpy.m4`
Checks for `wmempcpy` in a way compatible with gnulib’s `<wchar.h>` wrapper. It forces system extensions and `restrict`, then uses `AC_CHECK_FUNCS_ONCE` to set `HAVE_WMEMPCPY`. Integration is straightforward; the main point is that declaration shape in the generated header depends on both extensions and C qualifier support.

## `sources/binutils-gdb/gnulib/import/m4/year2038.m4`
Implements the configure-time policy for post-2038 timestamps. `gl_YEAR2038_EARLY` handles MinGW-specific 64-bit `time_t` enabling, while `gl_YEAR2038_BODY` tests whether `time_t` spans past 2038, tries `_TIME_BITS=64` with `_FILE_OFFSET_BITS=64`, and otherwise warns or fails depending on build context and user options. This file is critical for timestamp ABI selection; the major risk is silent 32-bit `time_t` unless these checks fire.

## `sources/binutils-gdb/gnulib/import/m4/zzgnulib.m4`
Late-sorting support file that redefines `AC_PROG_CC` to append `gl_COMPILER_CLANG` and `gl_COMPILER_PREPARE_CHECK_DECL`. `gl_ZZGNULIB` is just a witness macro to ensure Automake includes this file after other gnulib `.m4` files. Integration role is build-system ordering: it changes compiler setup by wrapping a core Autoconf macro.

## `sources/binutils-gdb/gnulib/import/malloc.c`
Implements `rpl_malloc`, a glibc-compatible replacement that never passes zero to the real allocator and normalizes `errno`. It uses `xalloc_oversized` to reject overflow-sized requests, forces `ENOMEM` on overflow or, on non-POSIX malloc platforms, on null return. Integration role is a replacement symbol selected by configure; the behavioral contract is specifically about zero-size and `errno` semantics.

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer.h`
Declares the scratch-buffer abstraction: stack-backed by default (`__space` is 1024 bytes, `max_align_t`-aligned) with optional heap growth. Important APIs are `scratch_buffer_init`, `scratch_buffer_free`, `scratch_buffer_grow`, `scratch_buffer_grow_preserve`, `scratch_buffer_set_array_size`, and `scratch_buffer_dupfree`, all thin inline wrappers around `__libc_*` functions with hidden-proto hooks. Study note: the contract explicitly allows failure paths that free/reset the old buffer while keeping it safe to `scratch_buffer_free`.

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_dupfree.c`
Implements `__libc_scratch_buffer_dupfree`. If the buffer still uses inline storage, it allocates a new heap copy and `memcpy`s; if already heap-backed, it `realloc`s down/up to the requested `size` and returns either the resized pointer or the original pointer on failure. Integration is ABI-oriented via `libc_hidden_def`; subtle point: the heap-backed failure path preserves ownership by returning the old pointer.

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_grow.c`
Implements non-preserving growth for scratch buffers. It doubles `buffer->length`, frees the old storage first, guards overflow by checking `new_length >= old_length`, then mallocs and either installs the heap buffer or resets to inline storage with `ENOMEM`. Risk: contents are intentionally discarded, and failure destroys previous heap contents rather than preserving them.

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_grow_preserve.c`
Implements preserving growth for scratch buffers. It doubles the size, either allocates/copies from inline storage or `realloc`s an existing heap buffer, and on heap `realloc` failure it frees the old heap block and reinitializes the buffer. Integration mirrors the header’s contract; the important study note is that “preserve” only applies on success, not on failure.

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_set_array_size.c`
Implements capacity sizing for an array of `nelem * size` bytes. It performs a half-width fast-path overflow check, preserves the current buffer if already large enough, otherwise frees old storage, allocates the exact new size, and resets to inline storage on failure. Risk: contents are not preserved, and overflow or allocation failure discards prior heap data.

## `sources/binutils-gdb/gnulib/import/malloca.c`
Implements heap-backed `mmalloca` plus `freea` for the “large allocation” path of `malloca`. With `HAVE_ALLOCA`, it encodes heap-vs-stack provenance in pointer alignment and a one-byte back-offset (`small_t`), using `sa_alignment_max` from the header; without `alloca`, it degenerates to `malloc`. The ABI contract is subtle: `freea` validates alignment and aborts on invalid pointers, so callers must only pass results from `malloca`/`mmalloca`.

## `sources/binutils-gdb/gnulib/import/malloca.h`
Public interface for safe stack/heap hybrid allocation. It defines `safe_alloca`, `malloca`, `nmalloca`, and `freea`, plus the alignment machinery (`sa_alignof`, `sa_alignment_max`) that underpins the tagged-pointer scheme used in `malloca.c`; `mmalloca` carries allocation/deallocation attributes. Study note: the hardcoded 4032-byte threshold is a stack-safety policy, not a platform query.

## `sources/binutils-gdb/gnulib/import/math.c`
Tiny compilation unit that forces emission of inline functions declared in gnulib’s `math.h`. It defines `_GL_MATH_INLINE` as `_GL_EXTERN_INLINE`, includes `"math.h"`, and adds a dummy typedef to avoid an empty translation unit. Integration role is code generation support for the large template header.

## `sources/binutils-gdb/gnulib/import/math.in.h`
Template for a GNU-like `<math.h>` wrapper; the visible excerpt shows include-guard tricks for recursive includes, macro normalization for `NAN`/`HUGE_VAL*`/`FP_ILOGB*`, C++ alias helpers, portability warnings, and a very large matrix of `@GNULIB_*@`, `@HAVE_*@`, and `@REPLACE_*@`-driven declarations/macros for math functions and classifiers (`isfinite`, `isinf`, `isnan`, `signbit`). Dependencies include gnulib inline/alias/warning macros and configure-time substitutions, and this header has strong ABI impact because it can redirect public function names to `rpl_*` replacements. Risk/study note: only a partial visible slice is present, but even this slice shows high complexity around C++ overloads, compiler builtins, Windows aliasing, and macro-vs-function portability.

## `sources/binutils-gdb/gnulib/import/mbrtowc-impl-utf8.h`
Shared UTF-8 decoding fragment used inside multibyte-to-wide conversion code. It decodes 1- to 4-byte UTF-8 sequences, rejects overlong forms, surrogates, and code points past `U+10FFFF`, uses `FITS_IN_CHAR_TYPE` to gate destination-width compatibility, and jumps to surrounding `success`, `incomplete`, or `invalid` labels. Integration role is performance and correctness for UTF-8 locales without calling libc `mbtowc`.

## `sources/binutils-gdb/gnulib/import/mbrtowc-impl.h`
Core implementation body for gnulib-defined `mbrtowc`/`mbrtoc32` when gnulib owns `mbstate_t`. It manages a 4-byte buffered state format, handles the special `s == NULL` reset case, dispatches on locale encoding via `locale_encoding_classification`, includes the UTF-8 fast path, and otherwise uses `mbtowc_with_lock` plus encoding-specific incomplete/invalid heuristics for legacy multibyte encodings. The study-critical risk is the explicit assumption set documented in code: state-independent encodings, max 4 bytes per character, and custom interpretation of `mbstate_t`.

## `sources/binutils-gdb/gnulib/import/mbrtowc.c`
Builds either a full gnulib `mbrtowc` or an `rpl_mbrtowc` wrapper around the system function, depending on `GNULIB_defined_mbstate_t`. In the gnulib-owned path it provides threading support hooks (`pthread`, C11 threads, Windows), internal state storage, and includes `mbrtowc-impl.h`; in the wrapper path it papers over multiple platform bugs such as bad NULL handling, bad return values, stored-incomplete-state issues, and C-locale `EILSEQ` misbehavior. Integration ties together charset dispatch, locking, and portability macros; study note: this file is the behavioral center of gnulib’s multibyte decoding story.

## `sources/binutils-gdb/gnulib/import/mbsinit.c`
Implements `mbsinit` both for gnulib-owned `mbstate_t` and for system `mbstate_t`. In the gnulib-defined path, the initial state means buffered-byte count zero in the first byte; otherwise it uses platform-specific heuristics, notably a 32-bit zero check for Windows and a first-byte check elsewhere. Risk: the fallback path admits uncertainty (“maybe this definition works”), so exact non-gnulib semantics depend on platform layout conventions.

## `sources/binutils-gdb/gnulib/import/mbsrtowcs-impl.h`
Shared implementation template for wide-string conversion functions like `mbsrtowcs` and related variants. It iterates through the source string, computes bounded source availability with an optimized `strnlen1` pattern, calls macro-supplied `MBRTOWC`, updates `*srcp` only in the storing variant, and preserves caller state by copying `mbstate_t` when `dest == NULL`. Integration is template-based via `FUNC`, `DCHAR_T`, `INTERNAL_STATE`, and `MBRTOWC`; the main risk is that bad input returns `EILSEQ` while leaving `*srcp` at the faulting position.

## `sources/binutils-gdb/gnulib/import/mbsrtowcs-state.c`
Defines the internal static `mbstate_t` object used by `mbsrtowcs`/`mbsnrtowcs` when callers pass `NULL` state. The initializer logic is ABI-sensitive: ELF relies on BSS zeroing, while other platforms force `= { 0 }` to avoid known issues on older macOS. This file is small but important because it centralizes the hidden conversion state object.

## `sources/binutils-gdb/gnulib/import/mbsrtowcs.c`
Instantiates the generic `mbsrtowcs` implementation. It includes `<wchar.h>`, error/limits helpers, imports `_gl_mbsrtowcs_state`, binds `FUNC`, `DCHAR_T`, `INTERNAL_STATE`, and `MBRTOWC`, then includes `mbsrtowcs-impl.h`. Integration role is straightforward template instantiation; study it together with the impl header rather than in isolation.

## `sources/binutils-gdb/gnulib/import/mbtowc-impl.h`
Defines `mbtowc` on top of `mbrtowc`. It resets a local `mbstate_t`, delegates to `mbrtowc`, converts both incomplete and invalid results into `EILSEQ`/`-1`, and preserves the legacy `mbtowc` return convention of `0` for NUL and byte count otherwise. Integration note: this intentionally discards statefulness, matching the comment that state-dependent encodings are not supported here.

## `sources/binutils-gdb/gnulib/import/mbtowc-lock.c`
Implements the shared internal lock accessor used by `mbrtowc`/`mbrtoc32` when libc `mbtowc` is not thread-safe. Depending on platform it exports `gl_get_mbtowc_lock` returning a Windows `CRITICAL_SECTION *`, `pthread_mutex_t *`, or C11 `mtx_t *`; it also handles DLL export mechanics and a MinGW/Cygwin import-pointer compatibility hack. This file is ABI-relevant because the lock accessor symbol may cross shared-library boundaries.

## `sources/binutils-gdb/gnulib/import/mbtowc-lock.h`
Defines `mbtowc_unlocked` and `mbtowc_with_lock`, selecting no lock, Windows critical sections, POSIX mutexes with optional weak-symbol detection, or C11 `mtx_t` based on configuration. It also resets libc `mbtowc`’s hidden internal state via `mbtowc(NULL, NULL, 0)` before each real conversion, which is essential to make the wrapped primitive usable. Study note: this header encodes the runtime decision of whether libpthread is actually in use, not just whether it was available at build time.
