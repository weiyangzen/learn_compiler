## `sources/pkg-config/glib/glib/gatomic.c`
- Implements GLib’s low-level atomic integer/pointer API, with three backends selected at compile time: GCC `__sync_*` lock-free builtins, Win32 `Interlocked*`, or a global `pthread_mutex_t` fallback when `G_ATOMIC_LOCK_FREE` is unset.
- Important symbols: exported function forms such as `(g_atomic_int_get)` and `(g_atomic_pointer_or)` deliberately use parenthesized names so they coexist with macro front-ends from `gatomic.h`; `g_atomic_int_exchange_and_add()` is retained only as a deprecated compatibility wrapper to `g_atomic_int_add()`.
- Dependencies/config: `config.h` drives `G_ATOMIC_LOCK_FREE`, `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`, `G_PLATFORM_WIN32`, and `GLIB_SIZEOF_VOID_P`; fallback path depends on `pthread`.
- Integration role: this is explicitly documented as one of the lowest layers of GLib, intended for use by threads, memory allocation, refcounting, and other core subsystems without calling back into higher GLib facilities.
- Risks/study notes: semantics are full barriers only, not acquire/release; mutex fallback is only atomic relative to GLib within one process; Win32 path emulates missing bitwise interlocked ops for older MSVC via CAS loops; mixing direct loads/stores with this API is documented as unsafe.

## `sources/pkg-config/glib/glib/gatomic.h`
- Declares the public atomic API and, on GCC lock-free builds, replaces many calls with statement-expression macros that directly emit `__sync_*` builtins plus size/type assertions.
- Important symbols: `g_atomic_int_*`, `g_atomic_pointer_*`, availability annotations (`GLIB_AVAILABLE_IN_*`), and macro wrappers using `G_STATIC_ASSERT`, `G_GNUC_EXTENSION`, and explicit casts to keep pointer-sized operations type-checked.
- Dependencies/config: gated by `__GLIB_H_INSIDE__`/`GLIB_COMPILATION`; fast-path macros require both `G_ATOMIC_LOCK_FREE` and `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`; otherwise macros forward to the real function symbols in `gatomic.c`.
- Integration role: this header is the main ABI surface consumers include; the macro path avoids call overhead and enforces operand widths at compile time.
- Risks/study notes: pointer macros assume pointee size equals `gpointer`; fallback macros rely on the “macro does not recursively expand itself” trick to reach the function symbol; the deprecation annotation names `g_atomic_add`, which looks inconsistent with the actual replacement function `g_atomic_int_add()`.

## `sources/pkg-config/glib/glib/gbacktrace.c`
- Provides debugging-only error interaction helpers: `g_on_error_query()` prompts the user to exit, halt, print a stack trace, or proceed; `g_on_error_stack_trace()` invokes a debugger or traps/aborts depending on platform.
- Important symbols: global `volatile gboolean glib_on_error_halt`, UNIX-only helper `stack_trace()`, and `stack_trace_done`/`stack_trace_sigchld()` for the gdb subprocess protocol.
- Dependencies/config: highly platform-conditional; uses `fork()`, `pipe()`, `select()`, `waitpid()`, `execvp("gdb", ...)` on UNIX/BeOS, and `MessageBox`, `IsDebuggerPresent`, `G_BREAKPOINT()` on Windows.
- Integration role: intended to be called from log/error handlers during development, not as general runtime crash reporting.
- Risks/study notes: UNIX stack tracing is fragile and old-school by design, scraping only gdb lines beginning with `#`; `glib_on_error_halt` uses a busy spin; signal handling and global state are not robust for concurrent use; non-interactive stdin/stdout defaults to immediate exit.

## `sources/pkg-config/glib/glib/gbacktrace.h`
- Declares the public debugging helpers `g_on_error_query()` and `g_on_error_stack_trace()`, plus the architecture-specific `G_BREAKPOINT()` macro.
- Important symbols: `G_BREAKPOINT()` emits `int $03`, `int 3h`, `__debugbreak()`, alpha `bpt`, or falls back to `raise(SIGTRAP)` depending on compiler/CPU.
- Dependencies/config: guarded as a GLib internal/public header; depends on `signal.h` and compiler/architecture predefines.
- Integration role: gives GLib and callers a portable breakpoint primitive used by `gbacktrace.c` and potentially by debugging code elsewhere.
- Risks/study notes: behavior is intentionally low-level and architecture-specific; fallback `SIGTRAP` path depends on runtime signal semantics.

## `sources/pkg-config/glib/glib/gbase64.c`
- Implements Base64 encode/decode, including incremental streaming APIs (`g_base64_encode_step()`, `g_base64_encode_close()`, `g_base64_decode_step()`) and one-shot helpers.
- Important symbols: `base64_alphabet`, `mime_base64_rank[256]`, and the state/save protocol where partial input is carried across calls via caller-provided `gint`/`guint` slots.
- Dependencies/config: uses GLib allocation/assert/error helpers from `gtestutils.h`, `glibintl.h`, and `config.h`; otherwise pure C/string logic.
- Integration role: reusable text/binary conversion utility for other GLib subsystems and applications, with both allocation-free incremental operation and convenience allocation helpers.
- Risks/study notes: decoder ignores non-Base64 bytes by mapping them to `0xff`, so whitespace/junk is skipped rather than rejected; `g_base64_decode_inplace()` rejects very short input (`input_length > 1`); docs mention 72-column line breaking, but the encoder inserts `\n` after 19 quartets (76 chars), so documentation and code do not match.

## `sources/pkg-config/glib/glib/gbase64.h`
- Declares the Base64 streaming and one-shot APIs, including ownership annotations (`G_GNUC_MALLOC`) for allocating helpers.
- Important symbols: encode/decode step functions accept caller-managed `state`/`save` scratch storage, which is part of the public streaming contract.
- Dependencies/config: public GLib header gated by normal include rules; only depends on `gtypes.h`.
- Integration role: stable ABI for callers needing RFC-style Base64 encoding/decoding without pulling in higher-level facilities.
- Risks/study notes: callers must size output buffers correctly and preserve `state`/`save` across incremental calls; the header does not expose validation/error-reporting because decoding is permissive.

## `sources/pkg-config/glib/glib/gbitlock.c`
- Implements tiny lock primitives that use one bit inside an integer or pointer-sized word as a contended lock: `g_bit_lock`, `g_bit_trylock`, `g_bit_unlock`, and pointer equivalents.
- Important symbols: futex helpers `g_futex_wait()`/`g_futex_wake()`, fallback `WaitAddress` list for emulated futexes, `g_bit_lock_contended[11]` contention classes, and `g_futex_int_address()` for mapping pointer locks onto a 32-bit futex word.
- Dependencies/config: selects Linux futex syscalls when `HAVE_FUTEX` is available, otherwise emulates with `GMutex`, `GCond`, `GSList`, `GSlice`; uses `gatomic.h`; x86/amd64 GCC may use inline `asm goto` `bts`/`btr` instructions.
- Integration role: lower-overhead synchronization primitive for GLib internals where embedding a full mutex is too expensive, especially in pointer-tagged/internal state words.
- Risks/study notes: locking two different bits in the same integer is explicitly unsupported and may deadlock; pointer locks are restricted to low 32 bits; futex emulation serializes through a global mutex/list; wakeups may be spurious, so callers rely on retry loops.

## `sources/pkg-config/glib/glib/gbitlock.h`
- Declares the bit-lock API for integer and pointer-sized storage and adds GCC-only wrapper macros for pointer variants.
- Important symbols: `g_bit_lock`, `g_bit_trylock`, `g_bit_unlock`, `g_pointer_bit_*`; pointer macros use `G_STATIC_ASSERT(sizeof *(address) == sizeof (gpointer))`.
- Dependencies/config: depends only on `gtypes.h` and standard GLib header guards; GCC gets extra compile-time type checking for pointer locks.
- Integration role: public entry point for the low-level lock-bit facility implemented in `gbitlock.c`.
- Risks/study notes: pointer wrappers preserve the function name while forcing size correctness; there is no equivalent macro checking for plain integer bit locks.

## `sources/pkg-config/glib/glib/gbookmarkfile.c`
- Full implementation of `GBookmarkFile`: parses, stores, mutates, and serializes XBEL-based desktop bookmark files with freedesktop bookmark metadata, applications, groups, icons, privacy flag, and timestamps.
- Important symbols: internal structs `BookmarkAppInfo`, `BookmarkMetadata`, `BookmarkItem`, `_GBookmarkFile`; parser state machine (`STATE_*` enum, `ParseData`, `markup_parser`); serializers `bookmark_*_dump()`; public mutators/accessors like `g_bookmark_file_set_app_info()` and `g_bookmark_file_move_item()`.
- Dependencies/config: built on many GLib subsystems (`GMarkup`, `GHashTable`, `GList`, `GString`, `GSlice`, file utils, shell quoting/unquoting, time helpers, errors/quarks); XML namespaces are tracked manually in `map_namespace_to_name()`.
- Integration role: higher-level document model for freedesktop bookmark interchange, backed by a list for stable output order plus a hash table for URI/app lookup speed.
- Risks/study notes: parser namespace handling is explicitly a simplified, non-conformant approximation; bookmarks without registered applications are silently skipped on serialization; `g_bookmark_file_set_groups()` documents `groups == NULL` as valid but hard-fails on `groups != NULL`; `g_bookmark_file_get_mime_type()` only errors when metadata is absent, not when metadata exists but `mime_type` is still `NULL`; serialization mutates state by defaulting `icon_mime`; path search in `find_file_in_data_dirs()` generates candidates and relies on load failure rather than explicit existence checks.

## `sources/pkg-config/glib/glib/gbookmarkfile.h`
- Declares the opaque `GBookmarkFile` API and its error domain/enum for bookmark parsing and manipulation.
- Important symbols: `G_BOOKMARK_FILE_ERROR`, `GBookmarkFileError`, lifecycle/load/store functions, per-bookmark metadata accessors, application/group management, and movement/removal helpers.
- Dependencies/config: public header depends on `gerror.h` and `time.h`; all functions are availability-annotated for ABI stability.
- Integration role: the stable consumer-facing contract for bookmark document handling; implementation details remain opaque.
- Risks/study notes: this header documents several behavioral contracts that are worth cross-checking against implementation, especially nullable `groups`, error conditions for missing values, and application registration semantics.

## `sources/pkg-config/glib/glib/gbsearcharray.h`
- Self-contained inline implementation of a binary-searchable sorted array with configurable node size, comparator, and optional allocation flags.
- Important symbols: `GBSearchConfig`, `GBSearchArray`, `GBSearchCompareFunc`, flags `G_BSEARCH_ARRAY_ALIGN_POWER2` and `G_BSEARCH_ARRAY_AUTO_SHRINK`, plus helpers like `g_bsearch_array_lookup_fuzzy()`, `g_bsearch_array_insert()`, and `g_bsearch_array_replace()`.
- Dependencies/config: header-only; pulls in full `<glib.h>` and `string.h`; power-of-two growth uses `g_bit_storage()` unless `DISABLE_MEM_POOLS` is defined.
- Integration role: reusable low-level container for sorted POD-like nodes where callers manage comparison semantics and node contents.
- Risks/study notes: correctness depends entirely on caller-maintained sort order and comparator consistency; API works on raw bytes with no destructors; insertion/removal reallocate and memmove nodes, so stored element pointers are unstable; `g_bsearch_array_free()` ignores `bconfig`, confirming there is no per-node cleanup story.

## `sources/pkg-config/glib/glib/gbytes.c`
- Implements `GBytes`, an immutable refcounted byte-sequence object that can own memory from multiple allocators through a stored destructor callback.
- Important symbols: `_GBytes` fields (`data`, `size`, `ref_count`, `free_func`, `user_data`), constructors (`g_bytes_new*`), reference ops, equality/hash/compare helpers, and stealing optimization via `try_steal_and_unref()`.
- Dependencies/config: uses `gatomic.h` for thread-safe refcounting, `garray.h` for `GByteArray` conversion, `gslice.h` for object allocation, and common GLib memory/message helpers.
- Integration role: common immutable binary blob type that can be shared safely across subsystems, used as hash/table/tree keys and as a handoff format between mutable and immutable byte containers.
- Risks/study notes: zero-copy transfer in `g_bytes_unref_to_data()`/`_to_array()` only works when the last reference owns `g_free`-compatible storage; `g_bytes_new_from_bytes()` creates slices by holding a ref on the parent `GBytes`; equality/compare use raw `memcmp`, so semantics are purely bytewise.

## `sources/pkg-config/glib/glib/gbytes.h`
- Declares the public `GBytes` API for creation, slicing, refcounting, conversion back to mutable storage, and bytewise comparison/hash operations.
- Important symbols: constructors separating copy/take/static/free-func ownership models, `g_bytes_unref_to_data()`, `g_bytes_unref_to_array()`, and `g_bytes_hash`/`g_bytes_equal`/`g_bytes_compare`.
- Dependencies/config: public GLib header depending on `gtypes.h` and `garray.h`; availability annotations define ABI surface.
- Integration role: consumer-facing immutable-bytes API that complements `GByteArray`.
- Risks/study notes: callers choose ownership semantics up front; API intentionally exposes no mutation path, only conversion to copied or stolen mutable storage.

## `sources/pkg-config/glib/glib/gcharset.c`
- Provides locale/charset discovery and locale-variant expansion: `g_get_charset()`, `g_get_codeset()`, `g_get_language_names()`, and `g_get_locale_variants()`, plus private alias lookup support.
- Important symbols: alias cache guarded by `G_LOCK_DEFINE_STATIC(aliases)`, per-thread caches via `GPrivate` (`GCharsetCache`, `GLanguageNamesCache`), locale parsing helpers `explode_locale()`/`append_locale_variants()`, and non-Windows alias-file support via `read_aliases()`/`unalias_lang()`.
- Dependencies/config: depends on `libcharset/libcharset.h`, GLib environment/hash/thread/string utilities, and optionally `gwin32.h`; Unix path `/usr/share/locale/locale.alias` is read lazily for language aliasing.
- Integration role: centralizes GLib’s view of current locale encoding and preferred language fallback chains, which other i18n/file lookup code can reuse.
- Risks/study notes: UTF-8 detection is substring-based (`strstr(charset, "UTF-8")`), not canonical-name-based; libcharset access is serialized because comments note leak/barrier issues; `g_get_language_names()` honors `LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG` precedence and always appends `"C"`; alias-loop protection hard-stops after 30 rewrites with a warning.

## `sources/pkg-config/glib/glib/gcharset.h`
- Declares the public charset and locale-variant APIs.
- Important symbols: `g_get_charset()`, `g_get_codeset()`, `g_get_language_names()`, and `g_get_locale_variants()`.
- Dependencies/config: small public header depending only on `gtypes.h` and standard GLib include discipline.
- Integration role: stable front door for locale/charset inspection used by callers that need encoding or localization fallback information.
- Risks/study notes: `g_get_language_names()` returns GLib-owned cached data, unlike `g_get_codeset()`/`g_get_locale_variants()`, which allocate.

## `sources/pkg-config/glib/glib/gcharsetprivate.h`
- Private companion header exposing `_g_charset_get_aliases()` for internal consumers that need alias lists for a canonical charset name.
- Important symbols: `_g_charset_get_aliases(const char *canonical_name)`.
- Dependencies/config: includes `gcharset.h`; clearly intended for internal use rather than external ABI.
- Integration role: narrow bridge between the public charset module and internal code that wants direct access to alias metadata built in `gcharset.c`.
- Risks/study notes: no ownership contract is restated here, so users need to infer from implementation that returned alias arrays are cache-owned and not caller-freed.
