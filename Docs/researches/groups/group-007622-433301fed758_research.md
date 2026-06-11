## `sources/pkg-config/glib/glib/gspawn.c`
- Purpose: Unix-side implementation of GLib process spawning APIs. It wraps `fork()`, `exec*()`, pipe setup, output capture, exit-status handling, and error translation into `GError`/`GSpawnError`.
- Important symbols: public entry points `g_spawn_async()`, `g_spawn_sync()`, `g_spawn_async_with_pipes()`, command-line helpers, and `g_spawn_check_exit_status()`. Internal core is `fork_exec_with_pipes()`, which optionally double-forks via `intermediate_child` to avoid zombies when auto-reaping.
- Dependencies: POSIX syscalls (`fork`, `execv`, `execve`, `waitpid`, `pipe`, `dup2`, `select`, `fcntl`, `signal`), GLib helpers (`GString`, `g_shell_parse_argv()`, `g_strerror()`, `g_environ_getenv()`, `g_close()`), and GLib error quarks.
- Integration role: foundational subprocess layer used by higher-level GLib tools and test infrastructure. `gtester.c` in this subset depends on `g_spawn_async_with_pipes()` and `g_spawn_close_pid()`.
- Risks/behavioral edges: `child_setup` runs after `fork()` and before `exec()`, so only async-signal-safe work is really safe; `select()`-based sync capture can hit fd-set limits for large descriptor numbers; `G_SPAWN_SEARCH_PATH` and the documented current-directory fallback have security implications; `ENOEXEC` falls back to `/bin/sh`; descriptor handling prefers `FD_CLOEXEC` walking over closing to avoid threaded fd reuse races.
- Study notes: error reporting from child to parent uses a dedicated pipe carrying small integer codes plus `errno`; `g_execute()` reimplements `execvp`-style PATH search and preserves `EACCES` if any candidate existed but was not executable; `g_spawn_close_pid()` is intentionally a no-op on this Unix build.

## `sources/pkg-config/glib/glib/gspawn.h`
- Purpose: public API contract for GLib process launching.
- Important symbols/configuration: `G_SPAWN_ERROR` and `G_SPAWN_EXIT_ERROR` quarks; `GSpawnError` enum maps spawn failures to portable error codes; `GSpawnFlags` controls descriptor inheritance, PATH lookup, stdio redirection, stdin inheritance, and `argv[0]`/file split behavior.
- Dependencies: `glib/gerror.h`, GLib availability macros, `GPid`, `GQuark`, and `gpointer`.
- Integration role: ABI surface that other GLib code and consumers compile against; it documents semantics that the Unix implementation in `gspawn.c` fulfills here, while Windows can redirect to UTF-8 suffixed variants via macros.
- Risks: docs explicitly warn that `GSpawnChildSetupFunc` is dangerous in threaded programs because locks held across `fork()` remain permanently locked in the child; `G_SPAWN_SEARCH_PATH_FROM_ENVP` shifts executable lookup to caller-supplied environment.
- Study notes: header-level Windows macro remapping (`g_spawn_async` -> `g_spawn_async_utf8`, etc.) is ABI-significant; `G_SPAWN_ERROR_2BIG` is a deprecated alias retained for compatibility.

## `sources/pkg-config/glib/glib/gstdio.c`
- Purpose: portability wrappers for pathname-based libc/syscall APIs and for `close()`, with Windows UTF-8 path conversion and selective Unix EINTR handling.
- Important symbols: wrappers like `g_access`, `g_open`, `g_stat`, `g_fopen`, `g_utime`, and `g_close`. On Windows they translate UTF-8 to UTF-16 and preserve `errno`; on Unix many just forward directly.
- Dependencies: platform headers, `g_utf8_to_utf16()`, `g_path_is_absolute()`, `g_path_skip_root()`, `g_free()`, `g_set_error_literal()`, `g_file_error_from_errno()`.
- Integration role: normalizes file/path behavior for the rest of GLib. `gspawn.c` uses `g_close()` to avoid unsafe retry behavior on `close()`.
- Risks: Windows file descriptors and `FILE*` are CRT-specific, so handles returned here are only safe with the same C runtime; `g_stat()` on Windows trims trailing separators except for roots; many Unix wrappers do not retry on `EINTR`, except `g_open()`.
- Study notes: `g_close()` intentionally treats `EINTR` as success, matching modern Unix guidance that retrying `close()` can close the wrong reused fd; the implementation file defines `G_STDIO_NO_WRAP_ON_UNIX` so actual wrapper functions are compiled even though the public header may macro-map names on Unix.

## `sources/pkg-config/glib/glib/gstdio.h`
- Purpose: public declarations/macros for GLib stdio/path wrappers.
- Important symbols/configuration: `GStatBuf` abstracts ABI differences in `struct stat`, especially 32-bit MSVC builds; on Unix, unless `G_STDIO_NO_WRAP_ON_UNIX` is defined, many APIs are macro aliases to libc (`g_open` -> `open`, etc.).
- Dependencies: `glib/gprintf.h`, `<sys/stat.h>`, GLib availability macros, and `FILE`.
- Integration role: gives callers a stable GLib-facing include while still avoiding unnecessary wrapper overhead on Unix.
- Risks: macro passthrough means behavior can differ between compilation units depending on `G_STDIO_NO_WRAP_ON_UNIX`; `GStatBuf` exists specifically to avoid ABI mismatches around `stat` layout on Windows/MSVC.
- Study notes: only a subset stays as real functions even on Unix (`g_access`, `g_chdir`, `g_unlink`, `g_rmdir`, `g_close`); most other names can be direct libc macros in user code.

## `sources/pkg-config/glib/glib/gstrfuncs.c`
- Purpose: core string utility implementation for copying, formatting, comparing, splitting, joining, escaping, numeric parsing/formatting, and error/signal string conversion.
- Important symbols: exported ASCII classification table `g_ascii_table`; locale-stable parsers `g_ascii_strtod()`, `g_ascii_strtoull()`, `g_ascii_strtoll()`; allocators like `g_strdup()`, `g_strndup()`, `g_strdupv()`; structural helpers `g_strsplit()`, `g_strjoinv()`, `g_strfreev()`, `g_strlcpy()/g_strlcat()`.
- Dependencies: libc locale/ctype/stdio/string APIs, optional xlocale APIs (`newlocale`, `uselocale`, `strtod_l`, `strtoull_l`, `strtoll_l`), GLib formatting/allocation/internationalization helpers, `GSList` support through called APIs.
- Integration role: low-level utility layer reused across this subset. `gspawn.c` uses `g_strerror()` and vector-free helpers; `gtester.c` uses split/free/concat/printf helpers heavily.
- Risks: several APIs are byte-oriented, not Unicode-aware (`g_strreverse`, `g_strsplit_set`, ASCII-only compare/casefold functions); deprecated locale-sensitive byte APIs (`g_strcasecmp`, `g_strdown`, etc.) are preserved but semantically unsafe for UTF-8; `g_ascii_strtod()` documentation notes localized `inf`/`nan` forms may still slip through.
- Study notes: fallback non-xlocale numeric parsing manually rewrites decimal points to honor C-locale parsing without changing global locale; `g_strsplit("")` deliberately returns an empty vector, not `[""]`; `g_strcompress()` warns on trailing backslash and keeps partial output.

## `sources/pkg-config/glib/glib/gstrfuncs.h`
- Purpose: public declaration surface for GLib string utilities.
- Important symbols/configuration: `GAsciiType` bit flags, `g_ascii_table`-driven classification macros, `G_STR_DELIMITERS`, `G_ASCII_DTOSTR_BUF_SIZE`, allocation annotations (`G_GNUC_MALLOC`, `G_GNUC_NULL_TERMINATED`, etc.), and deprecated legacy string APIs.
- Dependencies: `glib/gmacros.h`, `glib/gtypes.h`, `stdarg.h`.
- Integration role: widely included utility header; exposes both inline-like macro classifiers and ABI-stable function declarations used across GLib.
- Risks: many APIs operate on raw bytes and require callers to know whether data is ASCII, locale text, or UTF-8; deprecated functions remain callable and can preserve old bugs.
- Study notes: `g_strstrip` is a macro composition of `g_strchomp(g_strchug())`; the header makes ASCII classification extremely cheap by indexing a shared lookup table rather than calling locale-sensitive libc predicates.

## `sources/pkg-config/glib/glib/gstring.c`
- Purpose: implementation of `GString`, GLib’s growable NUL-terminated byte/string buffer.
- Important symbols: growth helpers `nearest_power()` and `g_string_maybe_expand()`, lifecycle APIs (`g_string_new*`, `g_string_free`, `g_string_free_to_bytes`), mutation APIs (`append`, `prepend`, `insert`, `overwrite`, `erase`, `set_size`), and formatting/URI helpers.
- Dependencies: GLib allocation primitives, `GBytes`, UTF-8 helpers (`g_utf8_get_char_validated`, `g_utf8_skip`), ASCII case helpers, and `g_vasprintf()`.
- Integration role: shared mutable buffer type for text and binary-with-length use cases. `gspawn.c` uses `GString` to accumulate child stdout/stderr.
- Risks: `g_string_set_size()` leaves newly extended bytes uninitialized; `g_string_insert_unichar()` encodes by bit-width and does not visibly validate Unicode scalar range; growth is exponential and never shrinks automatically; public callers can hold raw `str` pointers that may become invalid after mutation.
- Study notes: implementation carefully handles self-insertion/overlap in `g_string_insert_len()`; invariants are `str[len] == '\0'` and `allocated_len > len`; `g_string_append_uri_escaped()` percent-encodes non-URI-safe bytes and optionally passes through validated UTF-8.

## `sources/pkg-config/glib/glib/gstring.h`
- Purpose: public `GString` type and API declarations.
- Important symbols/configuration: exposed struct fields `str`, `len`, `allocated_len`; full mutation/formatting API; inline optimization `g_string_append_c_inline()` enabled by `G_CAN_INLINE`; deprecated aliases `g_string_sprintf` and `g_string_sprintfa`.
- Dependencies: `glib/gtypes.h`, `glib/gunicode.h`, `glib/gbytes.h`, `glib/gutils.h`.
- Integration role: ABI-facing mutable string container used broadly in GLib and by downstream consumers.
- Risks: struct fields are public, so callers can violate invariants if they write them directly; inline `g_string_append_c` means ABI-compatible but behaviorally performance-sensitive builds depending on compiler config.
- Study notes: the API distinguishes byte-counted calls (`*_len`) from C-string calls; `g_string_free_to_bytes()` is the zero-copy transfer path for immutable handoff.

## `sources/pkg-config/glib/glib/gstringchunk.c`
- Purpose: pooled storage for many strings, with optional deduplication for “const” insertions.
- Important symbols: internal `GStringChunk` fields track current block list, next offset, and sizing; `g_string_chunk_insert_const()` uses a `GHashTable` to intern duplicates; `g_string_chunk_insert_len()` copies bytes into chunk storage and NUL-terminates them.
- Dependencies: `GHashTable`, `GSList`, GLib allocation/helpers, string functions.
- Integration role: memory-efficiency utility for workloads that accumulate many small strings with bulk lifetime management.
- Risks: no per-string free, so lifetime is chunk-wide only; strings inserted with `g_string_chunk_insert()` are not visible to the dedupe table used by `insert_const`; returned pointers become invalid after `clear`/`free`; implementation is not synchronized.
- Study notes: storage grows in powers of two from `default_size`; `insert_len()` can store embedded NUL bytes only up to the copied length, but returned pointers are still standard C strings only up to the first embedded NUL.

## `sources/pkg-config/glib/glib/gstringchunk.h`
- Purpose: public API for opaque `GStringChunk`.
- Important symbols: constructor/destructor/clear plus `insert`, `insert_len`, and `insert_const`.
- Dependencies: `glib/gtypes.h`.
- Integration role: exposes chunked-string allocation without exposing internal block/hash layout.
- Risks: API shape makes lifetime semantics explicit but easy to misuse if callers treat returned pointers as independently owned.
- Study notes: `insert_const` is semantic interning, not global string interning; `insert_len` is the only byte-counted entry point.

## `sources/pkg-config/glib/glib/gtester.c`
- Purpose: standalone GLib test runner that launches test binaries, streams `GTest` log protocol output, and writes an XML-like report.
- Important symbols/configuration: global mode flags (`gtester_quiet`, `subtest_mode_fatal`, `subtest_mode_perf`, etc.); CLI parsing in `parse_args()`; subprocess launch in `launch_test_binary()` using `g_unix_open_pipe()` plus `g_spawn_async_with_pipes()`; log decoding through `GTestLogBuffer` and `child_report_cb()`.
- Dependencies: `glib.h`, `glib-unix.h`, `gstdio.h`, Unix process APIs, main-loop APIs (`GIOChannel`, `g_io_add_watch_full`, child watches), and the spawn/string helpers from this subset.
- Integration role: consumer of GLib’s subprocess and string infrastructure, and bridge between test binaries and machine-readable logs. It injects `--GTestLogFD`, seed, path filters, skip counts, and mode flags into spawned test programs.
- Risks: `log_fd` defaults to `-1`, yet `test_log_printfe()` always writes to it, so running without `-o` appears to produce EBADF writes instead of falling back to stdout/stderr; `unset_cloexec_fdp()` clears all fd flags with `F_SETFD, 0`, not just `FD_CLOEXEC`; code uses raw `close()`/`write()`/`kill()` paths with minimal recovery and heavy global mutable state.
- Study notes: if a test binary dies mid-case, `launch_test()` detects an unclosed testcase and restarts the binary with `--GTestSkipCount` to continue remaining cases; `child_report_cb()` handles partial/nonblocking protocol reads and only stops once EOF/hangup is convincing; `main_selftest()` provides a built-in smoke test path.
