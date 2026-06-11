## `sources/pkg-config/glib/glib/gnulib/printf-args.h`
Defines the internal typed argument model used by the gnulib printf implementation. `arg_type`, `argument`, and `arguments` let parsing/fetch stages describe each `%` operand uniformly, including width/precision ints, strings, pointers, `%n` targets, and platform-gated wide/64-bit forms via `HAVE_WCHAR_T`, `HAVE_WINT_T`, `HAVE_LONG_LONG`, and `HAVE_INT64_AND_I64`. Integration point is `printf_fetchargs(va_list, arguments*)`, which must populate the union consistently with the parsed type table; the main risk is ABI mismatch between parsed type and actual `va_arg` extraction, especially across conditional integer-width paths.

## `sources/pkg-config/glib/glib/gnulib/printf-parse.c`
Implements `printf_parse()`, which scans a format string into `char_directives` plus an argument type table. Key logic handles positional arguments (`n$`), flags, `*` width/precision arguments, length modifiers (`h`, `l`, `L`, `j`, `z`/`Z`, `t`, optional `I64`), and maps conversions to `arg_type`; `REGISTER_ARG` grows the argument array and rejects ambiguous positional reuse with conflicting types. Dependencies are `printf-parse.h`, `printf-args.h`, libc allocation, and configuration macros controlling supported modifiers. Risks: parse failure frees allocated state and returns `-1`; unsupported wide/64-bit conversions error out at compile-time feature boundaries, so portability depends heavily on `config.h`.

## `sources/pkg-config/glib/glib/gnulib/printf-parse.h`
Declares the parsed-format structures and parser entry point for the gnulib formatter. `char_directive` records source spans, parsed flag bits, width/precision spans or argument indexes, normalized conversion character, and the resolved argument index; `char_directives` adds directive count plus max literal width/precision lengths used later to size temporary format buffers. It depends on `printf-args.h` and also renames `printf_parse` into a private GLib gnulib namespace. Study note: the header makes clear that parsing is not just syntactic; it also precomputes the required argument type vector.

## `sources/pkg-config/glib/glib/gnulib/printf.c`
Provides wrapper-style printf family entry points under `_g_gnulib_*`, implemented by formatting through `vasnprintf()`. `vfprintf`/`vsprintf`/`vsnprintf` all allocate a full formatted string first, then copy or write it; `vsnprintf` truncates with `MIN(length + 1, n)` and forces `string[n - 1] = 0` when `n > 0`. Dependencies are `vasnprintf.h`, `g-gnulib.h`, stdio/stdlib/string. Main risk is the extra allocation/copy compared with native stdio, but it centralizes positional-parameter support and behavior across platforms.

## `sources/pkg-config/glib/glib/gnulib/printf.h`
Public prototype header for the private gnulib-backed `_g_gnulib_*printf` family. It exposes the exact stdio-like signatures used by `gprintfint.h` to redirect GLib formatting when native printf support is insufficient. Integration role is narrow but important: this is the ABI boundary between GLib’s higher-level formatting API and the gnulib fallback implementation.

## `sources/pkg-config/glib/glib/gnulib/vasnprintf.c`
Core formatter that combines parsed directives plus fetched `va_list` arguments into a dynamically sized output buffer. Flow is `printf_parse()` -> `printf_fetchargs()` -> per-directive emission, either handling `%n` specially or constructing a mini format string and delegating each conversion to system `snprintf`/`sprintf`; `ENSURE_ALLOCATION` manages output growth, and `print_long_long()` is a manual fallback when the platform lacks usable `long long` formatting. Heavy conditional compilation covers `HAVE_SNPRINTF`, wide chars/strings, `HAVE_INT64_AND_I64`, `HAVE_LONG_DOUBLE`, `HAVE_ALLOCA`, and broken `wcslen` cases. Risks/study notes: this file is portability-critical and dense; pay attention to temporary buffer size estimation, `%n` side effects, platform-dependent `snprintf` return handling, and the fact that many bad states end in `abort()` because parser/type invariants are assumed to hold.

## `sources/pkg-config/glib/glib/gnulib/vasnprintf.h`
Declares `asnprintf()` and `vasnprintf()` with GCC `format(printf)` attributes when available. It also contains compatibility shims for older GCCs lacking `__attribute__`, `__format__`, or `__printf__` spellings. Integration role is to give compile-time format checking for the allocation-based formatter while keeping C/C++ compatibility.

## `sources/pkg-config/glib/glib/goption.c`
Implements GLib’s command-line option parser, including context/group management, help generation, argument conversion, parse hooks, rollback on failure, and argv compaction. Important internals are `GOptionContext`/`GOptionGroup`, change tracking via `Change`, deferred argv edits via `PendingNull`, helper parsers for int/double/int64, and the main `g_option_context_parse()` state machine for `--long`, grouped short options, `--`, help commands, aliases, and remaining args. Dependencies span core GLib containers/utilities, translation hooks, locale conversion, and some platform-specific `argv[0]` discovery. Risks/study notes: parsing mutates user storage and even temporarily mutates help-visible option metadata (short-name alias suppression), so the revert path is significant; optional-arg and unknown-option behavior are subtle, and Windows filename/locale conversion paths differ from Unix.

## `sources/pkg-config/glib/glib/goption.h`
Declares the public GOption API and the data contracts callers must follow. Key symbols are `GOptionFlags`, `GOptionArg`, callback typedefs, `GOptionEntry`, `G_OPTION_REMAINING`, and the context/group functions for configuration, parsing, translation, and help rendering. Integration role is user-facing CLI declaration: libraries expose `GOptionGroup`s, applications compose them into one parser. Study note: the comments document ownership rules and arg-data storage types, which are essential because `goption.c` writes directly into caller-provided locations.

## `sources/pkg-config/glib/glib/gpattern.c`
Implements compiled glob-style matching for `*` and `?` over UTF-8 strings. `GPatternSpec` stores a canonicalized pattern, min/max byte lengths, and a match strategy enum (`G_MATCH_ALL`, `_TAIL`, `_HEAD`, `_TAIL`, `_EXACT`); `g_pattern_spec_new()` compresses wildcard runs and may reverse the pattern to optimize tail-heavy matching, while `g_pattern_ph_match()` does the recursive wildcard walk. Dependencies are GLib UTF-8 helpers and memory utilities. Risks: matching mixes bytewise comparisons with UTF-8-aware stepping, so correct `string_length` and reversed-string handling matter; worst-case wildcard recursion is the main algorithmic hotspot to study.

## `sources/pkg-config/glib/glib/gpattern.h`
Public API for compiled/simple pattern matching. It keeps `GPatternSpec` opaque and exposes construction, equality, direct matching with optional reversed string, and convenience wrappers. Integration role is straightforward: callers that reuse a pattern should precompile it to avoid repeated canonicalization and reversal work.

## `sources/pkg-config/glib/glib/gpoll.c`
Implements `g_poll()` as a portability layer over `poll(2)`, Windows wait APIs, or a `select()` emulation. Build-time switches (`HAVE_POLL`, `G_OS_WIN32`, `GLIB_HAVE_SYS_POLL_H`, `BROKEN_POLL`) choose the backend; the Windows path translates `GPollFD` handles through `WaitForMultipleObjectsEx`/`MsgWaitForMultipleObjectsEx`, while the Unix fallback builds `fd_set`s for `select()`. Integration role is low-level main-loop waiting, especially for `GMainContext`. Risks/study notes: semantics differ sharply on Windows (`fd` is a HANDLE or `G_WIN32_MSG_HANDLE`, not a CRT fd), and backend differences affect timeout behavior, supported descriptors, and debug observability.

## `sources/pkg-config/glib/glib/gpoll.h`
Declares `GPollFD`, `GPollFunc`, formatting macros, and `g_poll()`. The header documents the cross-platform ABI caveat explicitly: on systems with native `poll()`, `GPollFD` must match `struct pollfd` layout; on Win32 the `fd` field instead carries waitable handles or a message sentinel. Study note: this is an API with platform-specific semantics even though the function name is uniform.

## `sources/pkg-config/glib/glib/gprimes.c`
Provides `g_spaced_primes_closest()` backed by a fixed table of ascending primes. The table is tuned for roughly 1.5x-2x spacing and is intended for sizing hash-like data structures. Integration role is internal capacity growth support; risk is minimal, with the only notable behavior being saturation at the largest known prime.

## `sources/pkg-config/glib/glib/gprimes.h`
Declares the prime-sizing helper as a pure/const-style utility (`G_GNUC_CONST`). It is a tiny internal/public support header for data structures that prefer prime capacities. Study note: the API guarantees “next larger known prime”, not primality search beyond the baked-in table.

## `sources/pkg-config/glib/glib/gprintf.c`
Implements GLib’s public printf family (`g_printf`, `g_snprintf`, `g_vasprintf`, etc.) as thin validated wrappers over either native or gnulib-backed internals from `gprintfint.h`. Important behavior: return values aim to follow C99 `snprintf`/`vsnprintf`, `g_vasprintf` adapts ownership when system `vasprintf` uses plain `malloc`, and the non-`vasprintf` fallback allocates using `g_printf_string_upper_bound(...)` from elsewhere. Dependencies are stdio/varargs plus `gprintfint.h`. Risks are mostly portability and allocator-boundary issues, which this layer exists to normalize.

## `sources/pkg-config/glib/glib/gprintf.h`
Public declarations for the exported GLib formatting API. It adds `G_GNUC_PRINTF` annotations for compile-time format checking and exposes only the common subset here (`g_snprintf` is implemented in `gprintf.c` but not visible in this header excerpt). Integration role is application/library-facing formatted output with GLib’s portability guarantees.

## `sources/pkg-config/glib/glib/gprintfint.h`
Internal dispatch header selecting either native stdio formatting or the gnulib fallback. `HAVE_GOOD_PRINTF` controls whether `_g_*printf` macros alias directly to libc or to `_g_gnulib_*` symbols from `gnulib/printf.h`. This file is the configuration hinge that lets `gprintf.c` remain platform-agnostic while preserving ABI names.

## `sources/pkg-config/glib/glib/gqsort.c`
Implements `g_qsort_with_data()` as a stable mergesort derived from glibc, not a quicksort despite the name. Core pieces are `msort_with_tmp()` and `msort_r()`, which choose specialized copy paths (`var` cases for 32-bit, 64-bit, word-sized, indirect pointer sorting for large element sizes) and allocate temporary storage on stack or heap depending on size. Dependencies include GLib allocators, `galloca`, and `GCompareDataFunc`. Risks/study notes: performance hinges on element size/alignment and indirect-sort thresholds; stability is guaranteed here, which is the key behavioral difference from standard `qsort`.

## `sources/pkg-config/glib/glib/gqsort.h`
Declares `g_qsort_with_data()`, adding user-data-aware comparison to a qsort-like interface. Integration role is a general stable sort utility for GLib internals and users. Study note: callers should not assume standard-library `qsort` instability or comparator signature here.

## `sources/pkg-config/glib/glib/gquark.c`
Implements the global quark/interned-string registry: string-to-id via `quark_ht`, id-to-string via `quarks[]`, with locking for mutation and atomic reads for lockless lookup. Important symbols are `g_quark_from_string`, `g_quark_from_static_string`, `g_quark_try_string`, `g_quark_to_string`, and the interning helpers; `quark_strdup()` uses block allocation for short strings, and `quark_new()` intentionally leaks old pointer arrays when growing to preserve lockless readers. Dependencies are GLib hash tables, atomics, locks, slice/memory utilities, and tracing hooks. Risks: global lifetime is effectively process-long, `from_static_string` is unsafe for unloadable module storage, and the design trades bounded leaks for read-side simplicity.

## `sources/pkg-config/glib/glib/gquark.h`
Public quark API plus the `G_DEFINE_QUARK` convenience macro. It defines `GQuark` as `guint32` and exposes both quark conversion and string interning functions. Integration role is foundational across GLib subsystems that need stable string keys or fast pointer-equality comparisons.

## `sources/pkg-config/glib/glib/gqueue.c`
Implements `GQueue` as a double-ended queue layered directly on `GList`, maintaining `head`, `tail`, and `length`. The file covers allocation/init/clear, push/pop at both ends and by index, sorted insert, shallow copy, search, unlink/delete of raw links, and helper wrappers around `GList` operations. Dependencies are mainly `glist`, `gslice`, and test/assert utilities. Risks/study notes: correctness depends on preserving link ownership invariants (`push_*_link` requires a detached single node), and many operations are linear-time because the backing structure is a doubly linked list, not a ring buffer.

## `sources/pkg-config/glib/glib/gqueue.h`
Declares the public `GQueue` struct and queue operations. Unlike many opaque GLib types, `GQueue` fields are public, so callers can stack-allocate with `G_QUEUE_INIT` or inspect `head`/`tail`/`length` directly while still relying on API helpers. Integration note: exposing the struct makes ABI/layout stability more important than for opaque containers.

## `sources/pkg-config/glib/glib/grand.c`
Implements GLib’s PRNG using Mersenne Twister, with both per-instance `GRand` and globally locked `g_random_*` APIs. Important configuration is `G_RANDOM_VERSION`, which switches between legacy 2.0 and newer 2.2 seeding/range-generation behavior; seeding comes from `/dev/urandom` when available or time/pid fallbacks otherwise, and `g_rand_int_range()` contains version-specific distribution logic to avoid modulo bias. Dependencies include environment lookup, time/process APIs, threading locks, and GLib memory helpers. Risks/study notes: this is deterministic for a given seed/version but not cryptographically secure, and reproducibility depends on the version selector as much as on the seed.

## `sources/pkg-config/glib/glib/grand.h`
Declares the `GRand` API and the global random helpers, with `g_rand_boolean`/`g_random_boolean` as macros over generated integers. The documented contract is half-open intervals for range functions and Mersenne Twister-backed portability. Integration role is user-facing pseudo-random generation; study note: the header advertises “good and fast” randomness, not security-strength entropy.
