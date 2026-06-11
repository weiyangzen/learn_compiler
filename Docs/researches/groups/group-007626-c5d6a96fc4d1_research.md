## `sources/pkg-config/glib/glib/guniprop.c`
- Purpose: core Unicode property and case-mapping implementation for GLib. It exposes classification (`g_unichar_is*`), case conversion (`g_unichar_to*`, `g_utf8_strup/down/casefold`), width checks, script lookup, and ISO 15924 script-code conversion.
- Important symbols/configuration: heavy macro layer over generated tables (`ATTR_TABLE`, `ATTTABLE`, `TYPE`, `IS*` helpers) to decode Unicode category and attribute data from `gunichartables.h`; special-case handling uses `special_case_table`, `title_table`, `casefold_table`, mirroring via `GLIB_GET_MIRRORING()`, script lookup via `g_script_easy_table`/`g_script_table`.
- Dependencies: relies on UTF-8 primitives such as `g_utf8_get_char()`, `g_unichar_to_utf8()`, decomposition and combining-class helpers, locale detection via `setlocale()` or `g_win32_getlocale()`, and generated Unicode metadata headers. `g_utf8_strup/down()` allocate with `g_malloc()` after a size-counting pass.
- Integration role: this is the semantic layer above raw UTF-8 decoding. `gutf8.c` provides byte/character mechanics; this file provides Unicode-aware meaning, locale-sensitive casing, terminal-width heuristics, and script metadata used by higher text, collation, and UI code.
- Risks: tables are version-bound and comments explicitly say width tables were last updated for Unicode 6.0, so behavior can lag newer Unicode; `g_unichar_isxdigit()` accepts any `G_UNICODE_DECIMAL_NUMBER`, not just ASCII/Latin hex digits; locale-sensitive casing contains handwritten Turkic/Lithuanian/Greek sigma logic with edge-case comments admitting simplifications.
- Study notes: trace `TYPE(c)` first, then special-case paths in `real_toupper()`/`real_tolower()`; distinguish single-codepoint case APIs from string case APIs that may expand into multiple codepoints; `g_unichar_iswide()` and `_cjk()` are interval-search based, not table-based.

## `sources/pkg-config/glib/glib/gurifuncs.c`
- Purpose: small RFC 3986-oriented URI helper implementation for scheme parsing plus percent-escape/unescape operations.
- Important symbols/configuration: `unescape_character()` decodes two hex digits; `g_uri_unescape_segment()` is the main worker with optional end pointer and illegal-character filtering; `g_uri_parse_scheme()` validates `ALPHA *( ALPHA / DIGIT / "+" / "-" / "." )` before `:`; `g_uri_escape_string()` delegates to `g_string_append_uri_escaped()`.
- Dependencies: GLib ASCII helpers (`g_ascii_xdigit_value`, `g_ascii_isalpha`, `g_ascii_isalnum`), allocation/string APIs (`g_malloc`, `g_strndup`, `GString`), and C `strchr`/`strlen`.
- Integration role: convenience API for higher-level URI/file/network code that needs component-safe escaping and validation without pulling in a full parser.
- Risks: unescape rejects escaped NUL and optionally caller-specified bytes, so behavior depends on correct `illegal_characters` choice; it does not validate full URI structure beyond scheme parsing; duplicate `#include "config.h"` is harmless but noisy.
- Study notes: `g_uri_unescape_string()` is just a wrapper; the real semantics live in segment unescaping and scheme parsing. Good file for understanding GLib’s “small focused utility” style.

## `sources/pkg-config/glib/glib/gurifuncs.h`
- Purpose: public declarations and URI character-set macros for the implementation in `gurifuncs.c`.
- Important symbols/configuration: defines RFC 3986 delimiter macro groups (`G_URI_RESERVED_CHARS_GENERIC_DELIMITERS`, `...SUBCOMPONENT_DELIMITERS`, `...ALLOWED_IN_PATH_ELEMENT`, `...ALLOWED_IN_PATH`, `...ALLOWED_IN_USERINFO`) and declares the four public functions.
- Dependencies: guarded for inclusion only through `<glib.h>` or GLib compilation; uses `gtypes.h` and `GLIB_AVAILABLE_IN_ALL` ABI annotations.
- Integration role: establishes source-level API and caller-facing constants for choosing escape policies by URI component.
- Risks: macros are literal string fragments, so misuse is easy if callers combine the wrong allowed-character set for a component; header exposes only simple APIs, not a full URI object model.
- Study notes: compare these macros directly against the `reserved_chars_allowed` parameter in `g_uri_escape_string()` to see intended usage.

## `sources/pkg-config/glib/glib/gutf8.c`
- Purpose: low-level UTF-8/Unicode encoding, validation, traversal, reversal, and conversion routines among UTF-8, UCS-4, and UTF-16.
- Important symbols/configuration: core macros `UTF8_COMPUTE`, `UTF8_GET`, `UTF8_LENGTH`, `UNICODE_VALID`; global `g_utf8_skip` byte-length table; validated decoder split between `g_utf8_get_char_extended()` and `g_utf8_get_char_validated()`; fast validators `fast_validate()`/`fast_validate_len()`.
- Dependencies: GLib conversion/error APIs (`GError`, `G_CONVERT_ERROR_*`, `g_set_error_literal`), allocation/string helpers, gettext for translated error strings, and platform-specific headers for charset/Windows support.
- Integration role: foundational text-processing layer used by higher Unicode-property code (`guniprop.c`) and by path, locale, file, and Windows interop code elsewhere in GLib.
- Risks: legacy 5- and 6-byte UTF-8 handling remains in encode/decode helpers even though Unicode-valid code points top out at 4 bytes; some APIs assume valid UTF-8 (`g_utf8_get_char`, `g_utf8_strncpy`, `g_utf8_strreverse`) and document undefined or unsafe behavior otherwise; `_g_utf8_make_valid()` repairs invalid bytes one byte at a time with U+FFFD, which is pragmatic but lossy.
- Study notes: separate “unsafe fast path” APIs from validated APIs; conversions generally do a first pass for size/counting and a second pass for materialization; `g_utf8_offset_to_pointer()` negative-offset logic uses the “stutter stepping” optimization called out in comments.

## `sources/pkg-config/glib/glib/gutils.c`
- Purpose: broad platform-utility implementation covering process/program naming, user/home/tmp/config/data directories, executable lookup, human-readable size formatting, setuid detection, and some legacy compatibility helpers.
- Important symbols/configuration: global caches protected by `G_LOCK_DEFINE_STATIC(g_utils_global)` and `g_once_init_*`; `UserDatabaseEntry` cache for username/realname/home; path lookup via `g_find_program_in_path()` with Win32-specific `PATHEXT` and module-directory search; XDG directory resolution for Unix and CSIDL/Known Folder logic for Windows; size formatting flags handled by `g_format_size_full()`.
- Dependencies: wide cross-module usage of GLib env/file/string/thread/unicode APIs plus OS interfaces (`getpwuid_r`, `gethostname`, `SHGetSpecialFolderLocation`, `GetModuleFileNameW`, etc.). Windows code depends on UTF-16/UTF-8 conversion helpers from `gutf8.c`.
- Integration role: central portability layer used by many higher subsystems to normalize filesystem locations, executable discovery, application naming, and human-readable reporting across Unix/Windows/macOS variants.
- Risks: file is stateful and cache-heavy, so environment changes after first call are often ignored unless explicit reload helpers exist; some comments admit thread-safety concerns or leak-on-reload tradeoffs; `g_set_prgname()` and `g_set_application_name()` are effectively one-way/global behaviors that can surprise libraries; Windows and Unix behavior intentionally diverge in several path-resolution cases.
- Study notes: read by concern area, not top-to-bottom. The most reusable clusters are `g_get_*dir()` XDG logic, `g_find_program_in_path()`, and `g_format_size_full()`. Watch the platform `#ifdef` structure: most behavior differences are compile-time, not runtime.

## `sources/pkg-config/glib/glib/gutils.h`
- Purpose: public utility header exposing directory, naming, formatting, debug, executable lookup, deprecated shutdown, and bit-manipulation APIs, plus inline definitions for small bit helpers.
- Important symbols/configuration: `G_VA_COPY` portability macro; inline/export configuration via `G_INLINE_FUNC`; public enums `GUserDirectory` and `GFormatSizeFlags`; inline implementations of `g_bit_nth_lsf`, `g_bit_nth_msf`, `g_bit_storage`; Win32 macro remapping of `g_get_system_data_dirs` to a module-aware inline helper.
- Dependencies: inclusion is restricted to `<glib.h>` or GLib compilation; depends on `gtypes.h`, GLib availability/deprecation macros, and platform/compiler feature macros from configuration headers.
- Integration role: ABI surface for `gutils.c`, while also embedding performance-sensitive bit helpers directly in headers.
- Risks: several APIs/macros are deprecated or platform-specialized (`g_atexit`, Win32 DLL main macro, `g_format_size_for_display`); inline behavior changes with compiler feature macros, so generated code shape can vary by toolchain.
- Study notes: header comments are important here because many semantics are policy-level, not implementation-level. The Win32 `g_get_system_data_dirs` macro indirection is easy to miss and affects call-site behavior.

## `sources/pkg-config/glib/glib/gvariant-core.c`
- Purpose: owns the private `GVariant` object layout and the thread-safe primitives that manage its lifecycle, serialised/tree representations, locking, floating refs, and child access.
- Important symbols/configuration: `struct _GVariant` with `type_info`, cached `size`, union of `serialised` (`GBytes`, data pointer) vs `tree` (`children`, count), `state` bitfield (`STATE_LOCKED`, `STATE_SERIALISED`, `STATE_TRUSTED`, `STATE_FLOATING`), and atomic `ref_count`. Core helpers include `g_variant_lock/unlock`, `g_variant_ensure_size`, `g_variant_ensure_serialised`, `g_variant_fill_gvs`, `g_variant_serialise`, and constructors from bytes/children.
- Dependencies: `gvariant-serialiser.h` and type-info layer drive size calculation, child extraction, normal-form checks, and actual byte layout; threading depends on `g_bit_lock` and atomic ops; storage ownership depends on `GBytes`, `g_slice`, `g_malloc`, `g_free`.
- Integration role: this is the narrow trusted core beneath the wider public GVariant API. Other files can manipulate variants through functions, but direct structure access is intentionally confined here for thread-safety and representation invariants.
- Risks: representation transitions are subtle: tree-form can become serialised lazily, so code touching children must hold the lock; `g_variant_take_ref()` uses atomic bit clearing rather than full locking and comments note odd races with simultaneous `g_variant_ref_sink()`; untrusted serialised data can propagate until explicitly normal-form-checked.
- Study notes: understand the two representations first, then trace lazy operations: `g_variant_get_size()` only computes size, `g_variant_get_data()` forces serialisation, `g_variant_get_child_value()` can either ref an existing child or slice from serialised bytes. The large comment block is effectively the design doc.

## `sources/pkg-config/glib/glib/gvariant-core.h`
- Purpose: small internal header exposing only the core constructor/introspection hooks needed by other internal GVariant code.
- Important symbols/configuration: declarations for `g_variant_new_from_children()`, `g_variant_is_trusted()`, and `g_variant_get_type_info()`.
- Dependencies: includes `gvarianttypeinfo.h`, public `gvariant.h`, and `gbytes.h`.
- Integration role: boundary header between the opaque public API and the internals that need limited access to construction and trust/type metadata without seeing the private struct definition.
- Risks: this is explicitly internal-facing despite normal header form; misuse outside the intended internal compilation units would couple callers to non-public semantics.
- Study notes: useful as a map of what the rest of GLib is allowed to ask from the core without breaking encapsulation.

## `sources/pkg-config/glib/glib/gvariant-internal.h`
- Purpose: internal/testing header exposing selected non-public GVariant parser symbols for tests and internal use.
- Important symbols/configuration: temporarily defines `__GLIB_H_INSIDE__` to bypass normal public-header include guards, then declares `g_variant_format_string_scan()` and `g_variant_format_string_scan_type()`.
- Dependencies: pulls in `gvariant-serialiser.h`, `gvarianttypeinfo.h`, and core GLib type headers after the include-guard hack.
- Integration role: narrow bridge for testing/parser internals without making those symbols part of the public API contract.
- Risks: the “Hack” around `__GLIB_H_INSIDE__` is deliberate but brittle-looking; this header is a reminder that include-discipline is enforced by macros, not only by directory layout.
- Study notes: there is no implementation here, but the declared functions indicate an internal format-string parser subsystem distinct from the runtime storage core in `gvariant-core.c`.
