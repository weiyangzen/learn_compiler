## `sources/pkg-config/glib/glib/gdatetime.c`
- Purpose: implements `GDateTime` as an immutable, refcounted Gregorian date/time with microsecond precision, timezone attachment (`GTimeZone *tz` + `interval`), conversion to/from Unix time, arithmetic, ISO week logic, and locale-aware formatting.
- Important symbols/config: internal storage is `days` since `0001-01-01` plus `usec` within day; conversion macros (`UNIX_TO_INSTANT`, `INSTANT_TO_UNIX`, `USEC_PER_*`), leap-year tables, and `HAVE_LANGINFO_TIME`/`HAVE_LANGINFO_OUTDIGIT` gates drive locale formatting behavior.
- Dependencies/integration: heavily depends on `gtimezone` for DST/offset resolution (`g_time_zone_adjust_time`, `g_time_zone_find_interval`, `g_time_zone_get_offset`), GLib allocation/atomics/strings, and locale conversion helpers for `g_date_time_format()`. This is the implementation behind the public API in `gdatetime.h`.
- Risks: `g_date_time_new()` only range-checks `day <= 31` and does not visibly reject invalid month/day combinations like February 31 despite the docs promising `NULL`; `g_date_time_add_full()` ends with `/* XXX validate */`, so post-adjustment bounds validation is incomplete; `g_date_time_to_timeval()` always returns `TRUE` even though its docs discuss range failure on 32-bit `long`; DST-gap normalization intentionally mutates requested wall-clock times.
- Study notes: arithmetic splits into “instant-based” (`g_date_time_add`) versus “calendar-based” (`add_days/months/years`) paths; ISO week/year handling is separate from Gregorian year; formatting is a custom `strftime` subset parser, not a libc passthrough.

## `sources/pkg-config/glib/glib/gdatetime.h`
- Purpose: public declaration surface for `GDateTime` and `GTimeSpan`.
- Important symbols/config: exposes `G_TIME_SPAN_{DAY,HOUR,MINUTE,SECOND,MILLISECOND}`, typedefs `GTimeSpan` to `gint64`, keeps `GDateTime` opaque, and marks add/transform functions with `G_GNUC_WARN_UNUSED_RESULT`.
- Dependencies/integration: includes `<glib/gtimezone.h>` and is guarded so it may only be included through `<glib.h>` unless building GLib itself.
- Risks: ABI depends on the opaque handle remaining stable while behavior is defined by `gdatetime.c`; callers must respect refcount ownership and immutability.
- Study notes: the header’s API shape makes the distinction between constructors, arithmetic, comparison, getters, timezone conversion, and formatting very explicit.

## `sources/pkg-config/glib/glib/gdir.c`
- Purpose: wraps platform directory iteration (`opendir/readdir` or `_wopendir/_wreaddir`) behind GLib filename-encoding rules.
- Important symbols/config: `_GDir` stores either `DIR *` or `_WDIR *`; private helpers `g_dir_open_with_errno()` and `g_dir_new_from_dirp()` support lower-level integration; Win32 compatibility aliases remap to UTF-8 entry points.
- Dependencies/integration: uses `gconvert` for UTF-8/UTF-16 and locale conversion, `gfileutils` error mapping (`G_FILE_ERROR`, `g_file_error_from_errno()`), and `glib-private.h` for private declarations consumed elsewhere in GLib.
- Risks: `flags` are documented as reserved but not validated; Unix `g_dir_read_name()` returns libc-owned `dirent->d_name`, so lifetime ends at next read/close; Win32 stores names in a fixed `utf8_buf[FILENAME_MAX*4]`, so unusually long entries depend on that sizing being sufficient.
- Study notes: `"."` and `".."` are filtered in both platform branches; the old Win32 non-UTF-8 ABI is preserved via alternate wrapper definitions.

## `sources/pkg-config/glib/glib/gdir.h`
- Purpose: public API for directory iteration.
- Important symbols/config: declares opaque `GDir`, plus `g_dir_open()`, `g_dir_read_name()`, `g_dir_rewind()`, `g_dir_close()`. On Win32, macros rename the public names to UTF-8 variants for ABI compatibility.
- Dependencies/integration: includes `<glib/gerror.h>` and conditionally `<dirent.h>` on Unix; meant to pair with the implementation in `gdir.c`.
- Risks: returned names are borrowed, not copied; callers must not assume ordering or stable storage.
- Study notes: this is a minimal wrapper API by design, leaving metadata queries to other file APIs.

## `sources/pkg-config/glib/glib/gen-iswide-table.py`
- Purpose: generator script that reads Unicode width-property data from `stdin` and emits interval tables for `g_unichar_iswide()` and `g_unichar_iswide_cjk()`.
- Important symbols/config: width buckets `W['A']`, `W['W']`, and `W['F'] = W['W']` intentionally merge fullwidth into wide; `write_intervals()` sorts codepoints and compresses adjacent runs into `{start,end}` pairs.
- Dependencies/integration: pure Python script, using only `sys`; output is plain text intended to be pasted into/generated for GLib Unicode tables.
- Risks: Python 2 print syntax makes it version-sensitive; it expands every codepoint in a range into memory before recompressing, which is simple but not optimal.
- Study notes: ambiguous-width (`A`) data is emitted for the CJK-specific table, while wide/fullwidth become the base “wide” table.

## `sources/pkg-config/glib/glib/gen-script-table.pl`
- Purpose: converts Unicode `Scripts.txt` into a compact `gscripttable.h`.
- Important symbols/config: `G_EASY_SCRIPTS_RANGE` is fixed at `0x2000`; codepoints below that get a dense `g_script_easy_table[]`, while higher ranges go into `g_script_table[]` entries of `{ start, chars, script }`.
- Dependencies/integration: expects exactly one input file, parses header comments to capture source filename, uppercases script names to match `G_UNICODE_SCRIPT_*` enum constants expected elsewhere in GLib.
- Risks: assumes input format stability and enum-name compatibility; no `strict` mode or schema abstraction, so malformed Unicode data hard-fails.
- Study notes: adjacent same-script ranges are merged late, reducing output size; the split “easy table + range table” is an optimization for common low codepoints.

## `sources/pkg-config/glib/glib/gen-unicode-tables.pl`
- Purpose: master Unicode-table generator for GLib character properties, decompositions, composition, line-break classes, special casing, and casefolding.
- Important symbols/config: supports `-decomp` and `-both`; scans a directory for `UnicodeData*.txt`, `LineBreak*.txt`, `SpecialCasing*.txt`, `CaseFolding*.txt`, and `CompositionExclusions*.txt`; emits `gunichartables.h`, `gunidecomp.h`, `gunicomp.h`, and `gunibreak.h`.
- Dependencies/integration: core data structures are large Perl arrays keyed by codepoint; category mappings become `G_UNICODE_*` enums, break mappings become `G_UNICODE_BREAK_*`, and many tables are page-compressed in 256-codepoint chunks with deduplicated rows.
- Risks: memory-heavy and assumption-heavy; several outputs still require `guint16` storage and explicitly `die` if composition/casefold data grows beyond BMP-era assumptions; ignores conditional special casing in data files and expects those to be handled in C code.
- Study notes: notable design tricks are the split around `0xE0000` to skip huge empty ranges, encoding special-case offsets above `0x1000000`, recursive canonical/compat decomposition expansion, and composition-table generation based on decomposed pairs after exclusion filtering.

## `sources/pkg-config/glib/glib/genviron.c`
- Purpose: implements environment-variable access and editable environment-array helpers in GLib filename encoding, with separate Unix and Win32 behavior.
- Important symbols/config: `g_environ_find()`, `g_environ_getenv/setenv/unsetenv()` operate on `char **envp`; process-wide APIs are `g_getenv`, `g_setenv`, `g_unsetenv`, `g_listenv`, `g_get_environ`. Win32 remaps to UTF-8 entry points and expands `%VAR%` references on reads.
- Dependencies/integration: uses `gmem`, `gstrfuncs`, `gconvert`, `gunicode`, `gquark`, plus libc `environ` on Unix and Win32 wide-character environment APIs on Windows. This is the portability layer higher-level GLib code relies on instead of raw `getenv()`.
- Risks: Unix `g_setenv()/g_unsetenv()` are explicitly not thread-safe; the fallback `putenv()` path leaks overwritten strings; Win32 `g_getenv()` interns returned values into `GQuark`, so values persist for process lifetime; `g_environ_setenv()` does not visibly validate non-`NULL` `value`.
- Study notes: the file cleanly separates “copy/transform an env array for child processes” from “mutate current process environment”, and Windows code updates both the CRT copy and the OS environment block.

## `sources/pkg-config/glib/glib/genviron.h`
- Purpose: public declarations for environment APIs.
- Important symbols/config: exports process-wide environment accessors plus editable environment-array helpers, with `G_GNUC_WARN_UNUSED_RESULT` on array-mutating helpers; Win32 macros rename to UTF-8-specific symbols.
- Dependencies/integration: includes `<glib/gtypes.h>` and is only intended via `<glib.h>`.
- Risks: callers must manage returned `char **` with `g_strfreev()` and must treat `g_getenv()` return values as borrowed/transient.
- Study notes: this header reflects GLib’s split between portable UTF-8 APIs and legacy platform ABI handling on Windows.

## `sources/pkg-config/glib/glib/gerror.c`
- Purpose: implements the core `GError` allocation, copying, matching, propagation, clearing, and message-prefix helpers.
- Important symbols/config: `g_error_new[_literal|_valist]`, `g_set_error[_literal]`, `g_propagate_error`, `g_clear_error`, `g_prefix_error`, and `g_propagate_prefixed_error`; warnings use the shared `ERROR_OVERWRITTEN_WARNING` text when error pileups occur.
- Dependencies/integration: relies on `g_slice` for allocation and `gstrfuncs` for formatted string creation/concatenation. This is the central runtime used by modules like `gdir` and `gfileutils` for recoverable error reporting.
- Risks: pileup paths warn but do not free the newly created/propagated error, so misuse leaks memory; `g_error_new_valist()` only warns on invalid `domain`/`format` for compatibility, meaning bad legacy callers can proceed into undefined behavior.
- Study notes: semantics are intentionally simple: `GError` is just domain/code/message, and all higher-level discipline is enforced by convention plus runtime warnings rather than type safety.

## `sources/pkg-config/glib/glib/gerror.h`
- Purpose: public `GError` type and API declarations.
- Important symbols/config: `struct _GError` is public and contains `domain`, `code`, `message`; declares constructors, copy/free, matching, set/propagate/clear, and prefix helpers with `G_GNUC_PRINTF` annotations for format checking.
- Dependencies/integration: includes `<glib/gquark.h>` because error domains are `GQuark`s; this header is foundational for any GLib API returning recoverable errors.
- Risks: public struct layout means callers can technically mutate fields directly, so correctness depends on convention; APIs assume `GError **` locations are initialized to `NULL`.
- Study notes: this header codifies the GLib error-reporting contract more than it hides implementation details.

## `sources/pkg-config/glib/glib/gfileutils.c`
- Purpose: large portability layer for file/path/tempfile utilities, filename-encoding-aware file IO, path manipulation, and `G_FILE_ERROR` mapping.
- Important symbols/config: implements `g_mkdir_with_parents`, `g_file_test`, `g_file_error_from_errno`, `g_file_get_contents`, `g_file_set_contents`, temporary-file helpers (`g_mkstemp[_full]`, `g_mkdtemp[_full]`, `g_file_open_tmp`, `g_dir_make_tmp`), path builders/splitters, `g_file_read_link`, and current-directory helpers. `G_DEFINE_QUARK (g-file-error-quark, g_file_error)` defines the error domain.
- Dependencies/integration: uses `gstdio` wrappers for UTF-8-on-Windows file access, `glibintl` for translated messages, and is consumed by modules like `gdir` for error translation and filename display. Platform branches cover POSIX, Win32, and some Linux-specific optimizations (`fallocate`, `btrfs`, `fsync` handling).
- Risks: `g_file_set_contents()` is only best-effort atomic and explicitly has a Windows delete/rename race; `g_file_test()` is unsuitable for authorization/safety checks due to TOCTOU; temp-name generation is predictable time/counter based but relies on `O_EXCL`/mkdir exclusivity for safety; `g_get_current_dir()` uses a static cached max path length, which is simple but not synchronization-heavy.
- Study notes: two recurring patterns are “convert OS/native errors into `G_FILE_ERROR` with human-display filenames” and “preserve GLib filename encoding across Unix/Windows”; path helpers also encode nuanced Win32 rules such as UNC roots and mixed slash/backslash handling.
