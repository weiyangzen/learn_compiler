## `sources/pkg-config/glib/glib/gchecksum.c`
- Purpose: implements GLib’s checksum engine behind `GChecksum`, with incremental and one-shot hashing for `MD5`, `SHA-1`, `SHA-256`, and `SHA-512`.
- Important symbols: `GChecksum` stores `type`, cached `digest_str`, and a union of per-algorithm state structs (`Md5sum`, `Sha1sum`, `Sha256sum`, `Sha512sum`); `digest_to_string()` produces lower-case hex, explicitly ABI-relevant via `hex_digits[]`.
- Algorithm internals: each hash has `*_sum_init()`, `*_sum_update()`, `*_sum_close()`, `*_sum_to_string()`, and `*_sum_digest()`; endianness is handled with `md5_byte_reverse` vs `sha_byte_reverse`.
- Public integration role: backs `g_checksum_new/reset/copy/free/update/get_string/get_digest` plus convenience wrappers `g_compute_checksum_for_data/string/bytes`; calling `get_string()` or `get_digest()` closes the state and prevents further updates.
- Dependencies: GLib allocation and utility APIs (`g_slice_*`, `g_new`, `g_free`, `g_strdup`, `g_bytes_get_data`), assertions/guard macros, and `GChecksumType` from the header.
- Risks: MD5 and SHA-1 remain exposed for compatibility but are weak for security-sensitive uses; several implementations are macro-heavy/unrolled and easy to break during maintenance; `sha512_sum_update()`’s high-word carry logic is subtle and worth scrutiny for very large inputs.
- Study notes: the file is a self-contained crypto implementation rather than a wrapper over OpenSSL/libgcrypt, so portability and ABI stability matter more than using platform crypto backends.

## `sources/pkg-config/glib/glib/gchecksum.h`
- Purpose: public API declaration for `GChecksum`.
- Important symbols: `GChecksumType` enum currently defines `G_CHECKSUM_MD5`, `G_CHECKSUM_SHA1`, `G_CHECKSUM_SHA256`, `G_CHECKSUM_SHA512`; `GChecksum` is opaque.
- API surface: lifecycle (`g_checksum_new/reset/copy/free`), streaming update/finalization (`g_checksum_update/get_string/get_digest`), digest size query (`g_checksum_type_get_length`), and one-shot helpers for raw data, strings, and `GBytes`.
- Dependencies: `glib/gtypes.h`, `glib/gbytes.h`, GLib availability macros, and `G_BEGIN_DECLS`/`G_END_DECLS`.
- Integration role: stable include-layer contract used by callers; implementation details stay private in `gchecksum.c`.
- Risks: enum may grow in future, so callers should not assume only four algorithms; API semantics around “closed after digest extraction” are behavioral contract, not visible in the type system.
- Study notes: direct inclusion is blocked unless through `<glib.h>` or during GLib compilation, reinforcing umbrella-header discipline.

## `sources/pkg-config/glib/glib/gconstructor.h`
- Purpose: compiler-abstraction macros for static constructors/destructors used at load/unload time.
- Important symbols/configuration: `G_HAS_CONSTRUCTORS`, `G_DEFINE_CONSTRUCTOR`, `G_DEFINE_DESTRUCTOR`, and optional `*_NEEDS_PRAGMA` / `*_PRAGMA_ARGS` paths for toolchains that require pragmas outside macros.
- Platform branches: GCC uses `__attribute__((constructor/destructor))`; newer MSVC uses `.CRT$XCU` allocation plus `_Pragma`; older MSVC and SunPro rely on explicit pragma choreography.
- Dependencies: compiler predefined macros and, for destructor emulation on MSVC, `atexit()`.
- Integration role: shared low-level header for library/module initialization patterns across compilers without scattering compiler conditionals in users.
- Risks: behavior is compiler/linker-section specific and easy to get wrong on unusual toolchains; the pre-Visual Studio 2008 constructor macro uses a fixed static symbol name `p`, which can collide if expanded multiple times in one translation unit.
- Study notes: comments document the required usage pattern clearly: pragma first when needed, then macro, then function body.

## `sources/pkg-config/glib/glib/gconvert.c`
- Purpose: implements charset conversion, locale/file-name conversion, and `file:` URI escaping/unescaping on top of `iconv` or a Windows fallback.
- Important symbols: `G_DEFINE_QUARK (g_convert_error, g_convert_error)` defines the error domain; `g_iconv_open/g_iconv/g_iconv_close` wrap raw converters; `g_convert*`, `g_locale_*`, `g_filename_*`, `g_uri_list_extract_uris()` provide higher-level APIs.
- Conversion flow: `open_converter()` normalizes errors; `g_convert_with_iconv()` manages dynamic output growth, reset-flush of iconv state, and UTF-8/locale error conversion; `g_convert_with_fallback()` retries via UTF-8 and substitutes either a caller fallback or `\u`/`\U` escapes.
- Filename handling: Unix uses per-thread `GFilenameCharsetCache` plus `G_FILENAME_ENCODING` / `G_BROKEN_FILENAMES`; Windows pretends GLib filename API is UTF-8 and adds 32-bit compatibility wrappers.
- URI handling: `g_escape_uri_string()`, `g_unescape_uri_string()`, `hostname_validate()`, `g_filename_to_uri()`, and `g_filename_from_uri()` implement `file:` URI round-tripping with platform-specific Windows drive handling.
- Dependencies: native `iconv` or bundled `win_iconv.c`, locale/charset helpers, UTF-8 utilities, path helpers, `GSList`, thread-local storage, and GLib error APIs.
- Risks: `g_convert*` is explicitly not suitable for streaming stateful encodings across multiple calls; filename charset cache refresh is keyed to locale charset and may not notice late `G_FILENAME_ENCODING` env changes alone; URI parsing is deliberately pragmatic rather than a full RFC validator.
- Study notes: this file mixes three concerns that often interact in GLib codebases: raw encoding conversion, platform filename policy, and human-display fallback behavior.

## `sources/pkg-config/glib/glib/gconvert.h`
- Purpose: public declarations for charset conversion, locale conversion, filename conversion, and URI/file-name helpers.
- Important symbols: `GConvertError` enum and `G_CONVERT_ERROR` quark; opaque `GIConv`; the `g_convert*`, `g_locale_*`, `g_filename_*`, and URI list APIs.
- Configuration/ABI: functions are annotated with `GLIB_AVAILABLE_IN_*` and `G_GNUC_MALLOC`; on Windows, macro remapping exposes UTF-8-specific symbol names (`g_filename_to_utf8_utf8`, etc.) while preserving source compatibility.
- Dependencies: `glib/gerror.h` plus standard GLib visibility/import machinery.
- Integration role: establishes the public contract consumed by higher-level GLib and GTK code for encoding boundaries.
- Risks: callers need to respect ownership and byte-count out-parameters; Windows macro aliasing means symbol-level ABI and source-level names intentionally diverge.
- Study notes: the header reflects GLib’s design choice that UTF-8 is the library’s internal string encoding, with explicit adapters at OS and file-system boundaries.

## `sources/pkg-config/glib/glib/gdataset.c`
- Purpose: implements keyed “datalist” attachment and location-based “dataset” attachment for arbitrary pointers, including destroy notifications.
- Core structures/symbols: `GDataElt` stores `key/data/destroy`; `_GData` is a variable-sized array of elements; `_GDataset` binds a `location` pointer to a datalist. Low pointer bits store flags/lock state via `G_DATALIST_GET_POINTER`, `G_DATALIST_SET_POINTER`, and `DATALIST_LOCK_BIT`.
- Concurrency model: standalone datalists use pointer bit-locking; datasets add a global `g_dataset_global` mutex plus `g_dataset_location_ht` hash and a one-entry cache `g_dataset_cached`.
- Mutation engine: `g_data_set_internal()` handles insert/replace/remove for both datalists and datasets, including special “remove without notify” behavior signaled by non-NULL fake destroy value; destroy callbacks are invoked only after unlinking.
- Public integration role: backs `g_dataset_*` and `g_datalist_*` APIs used by GObject-style metadata attachment and other side-channel storage patterns.
- Dependencies: atomic/pointer bit locks, `GHashTable`, `GQuark`, GLib allocators, and thread/trace infrastructure.
- Risks: pointer tagging assumes alignment and tightly couples storage to atomic pointer semantics; `g_dataset_foreach()` / `g_datalist_foreach()` are documented as not thread-safe; `g_datalist_foreach()` appears to call `func (d->data[i]...)` after locating key at index `j`, which looks fragile and possibly wrong if entries move during callbacks.
- Study notes: this is classic GLib infrastructure code optimized for small metadata tables and low allocation overhead, not for ordered traversal or lock-free reads.

## `sources/pkg-config/glib/glib/gdataset.h`
- Purpose: public API for keyed data lists (`GData`) and location-associated datasets.
- Important symbols: opaque `GData`, callback types `GDataForeachFunc` and `GDuplicateFunc`, plus `G_DATALIST_FLAGS_MASK`.
- API surface: init/clear/get/set/remove/foreach for datalists, duplication/CAS-style replacement (`g_datalist_id_dup_data`, `g_datalist_id_replace_data`), dataset lifecycle and lookup/mutation, and convenience macros mapping string keys to `GQuark`s.
- Configuration/ABI: string-key helpers are mostly macros layered on top of `GQuark` APIs, so much behavior is compile-time-expanded rather than symbol-based.
- Dependencies: `glib/gquark.h`, `GDestroyNotify`, and GLib availability macros.
- Integration role: user-facing façade over `gdataset.c`; especially important to code that wants side-data without modifying object layouts.
- Risks: macro helpers may hide repeated quark lookups or `g_quark_try_string()` no-op behavior on missing keys; flags are restricted to two public bits.
- Study notes: `g_datalist_id_replace_data()` is effectively a lock-protected compare-and-swap for keyed attachments, which is the most concurrency-aware API in this header.

## `sources/pkg-config/glib/glib/gdatasetprivate.h`
- Purpose: internal-only helper macros for dataset/datalist implementation.
- Important symbol: `G_DATALIST_GET_FLAGS(datalist)` masks low bits from the atomic datalist pointer.
- Dependencies: `gatomic.h` and `G_DATALIST_FLAGS_MASK` from the public header.
- Integration role: lets internal code read packed flag bits with atomic semantics and without taking the global dataset lock.
- Risks: relies on the public/private agreement that low pointer bits are reserved for flags and lock state.
- Study notes: tiny header, but it captures the core representation trick that makes `GData **` simultaneously store a pointer and small flags.

## `sources/pkg-config/glib/glib/gdate.c`
- Purpose: implements `GDate`, a compact day-level calendar type with conversion, arithmetic, parsing, comparison, and formatting.
- Representation: `GDate` caches both Julian-day and day/month/year forms and lazily materializes one from the other via `g_date_update_julian()` and `g_date_update_dmy()`. Static lookup tables `days_in_months` and `days_in_year` drive many calculations.
- API implementation highlights: constructors/validators, weekday/week-number computations, date arithmetic, leap-year logic, locale-sensitive parsing in `g_date_set_parse()`, and UTF-8-aware `g_date_strftime()`.
- Parsing subsystem: guarded by `g_date_global`; caches localized short/long month names, `dmy_order`, two-digit-year behavior, and locale-era adjustment; tokenization uses ASCII digit scanning plus UTF-8 casefold/normalization for month name matching.
- Formatting path: non-Windows uses `strftime()` in locale encoding with `g_locale_from_utf8()` / `g_locale_to_utf8()` around it; Windows has a large `win32_strftime_helper()` that synthesizes many date/time specifiers with Win32 locale APIs.
- Dependencies: `gconvert` for locale encoding bridges, UTF-8 utilities, thread locking, `time.h`, locale APIs, and Windows locale/time functions in the Win32 branch.
- Risks: `g_date_set_parse()` is intentionally heuristic and locale-dependent, not strict input validation; parser globals such as `using_twodigit_years` and `locale_era_adjust` are stateful and easy to mishandle across locale changes; time-related `strftime` specifiers are accepted by interface but semantically undefined because `GDate` has no real time component.
- Study notes: this code prioritizes portability and small-object efficiency over modern date/time rigor; the parsing/formatting paths are the most platform- and locale-sensitive parts.

## `sources/pkg-config/glib/glib/gdate.h`
- Purpose: public declaration of the `GDate` type and its day-level calendar API.
- Important symbols: public bitfield `struct _GDate`, scalar aliases `GTime`, `GDateYear`, `GDateDay`, enums `GDateDMY`, `GDateWeekday`, `GDateMonth`, and invalid sentinels like `G_DATE_BAD_JULIAN`.
- API surface: creation/free, validation, field access, parsing/setters, arithmetic, week/day helpers, comparison/clamping/ordering, and `g_date_strftime()`.
- Configuration/ABI: `GTime` is deprecated in favor of `time_t`; deprecated compatibility macros alias old accessor names to newer `g_date_get_*` functions.
- Dependencies: `time.h`, `glib/gtypes.h`, `glib/gquark.h`, plus GLib feature/visibility macros.
- Integration role: stable public contract for old-style date-only logic used across GLib consumers.
- Risks: the struct is publicly visible but explicitly unsafe to manipulate directly because either cached representation may be invalid; bitfield layout is ABI-sensitive and compiler-dependent, so the API contract is stronger than the raw layout suggests.
- Study notes: unlike newer `GDateTime`, this header is strictly about whole-day arithmetic and locale-facing formatting/parsing.
