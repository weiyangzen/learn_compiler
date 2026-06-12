# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_string.c

## Purpose
This file provides libarchive's internal dynamic string, wide-string, charset-conversion, Unicode normalization, and multi-representation string machinery. It is the implementation behind `archive_string.h`, and many format readers/writers depend on it to store names and convert between archive encodings, locale encodings, UTF-8, UTF-16, and wide-character forms.

## Important APIs/data structures
- `struct archive_string_conv`: the core conversion object. It links into `struct archive` caches, stores source/target charset names and codepages, keeps iconv descriptors or Windows conversion metadata, tracks normalization/UTF flags, and holds up to two staged converter callbacks plus a temporary UTF buffer.
- Resizable string primitives:
  - `archive_string_ensure()`, `archive_wstring_ensure()`
  - `archive_strncat()`, `archive_wstrncat()`, `archive_strcat()`, `archive_wstrcat()`
  - `archive_strappend_char()`, `archive_wstrappend_wchar()`
  - `archive_string_concat()`, `archive_wstring_concat()`
  - `archive_string_free()`, `archive_wstring_free()`
  - `archive_string_dirname()`
- Charset conversion APIs:
  - `archive_string_conversion_to_charset()`
  - `archive_string_conversion_from_charset()`
  - `archive_string_default_conversion_for_read()`
  - `archive_string_default_conversion_for_write()`
  - `archive_string_conversion_free()`
  - `archive_string_conversion_charset_name()`
  - `archive_string_conversion_set_opt()`
  - `archive_strncpy_l()`, `archive_strncat_l()`
- Locale and wide-char bridges:
  - `archive_wstring_append_from_mbs()`
  - `archive_string_append_from_wcs()`
- Multi-form string APIs:
  - `archive_mstring_clean()`, `archive_mstring_copy()`
  - `archive_mstring_get_mbs()`, `archive_mstring_get_utf8()`, `archive_mstring_get_wcs()`, `archive_mstring_get_mbs_l()`
  - `archive_mstring_copy_mbs[_len][_l]()`, `archive_mstring_copy_utf8()`, `archive_mstring_copy_wcs[_len]()`
  - `archive_mstring_update_utf8()`
- Internal Unicode/conversion helpers include UTF-8/UTF-16 decoders, CESU-8 handling, normalization helpers, iconv-based conversion, Windows codepage conversion, and best-effort fallback converters.

## Control flow
The base string layer is intentionally simple: append operations call `archive_string_ensure()`/`archive_wstring_ensure()` to grow buffers geometrically, then copy bytes/chars and maintain explicit length fields. Buffers never shrink, which favors reuse over minimizing retained capacity.

Charset conversion starts with `archive_string_conversion_to_charset()` or `archive_string_conversion_from_charset()`. These call `get_current_charset()` and `get_sconv_object()`, which reuses cached `archive_string_conv` instances per `struct archive` when possible. If missing, `create_sconv_object()` canonicalizes charset names, derives codepages, sets normalization and UTF direction flags, optionally opens iconv descriptors, and calls `setup_converter()` to build the actual conversion pipeline.

`setup_converter()` is the decision point for conversion behavior. It chooses direct Unicode converters, Windows codepage bridges, iconv-based conversion, UTF-8 repair for legacy libarchive 2.x output, normalization passes, or best-effort ASCII-preserving fallbacks depending on flags and platform capabilities. `archive_strncat_l()` then executes either one or two conversion stages, using `sc->utftmp` as an intermediate buffer when normalization and final conversion must be chained.

The `archive_mstring` layer lazily materializes alternate string forms. Getter functions first return cached representations if present; otherwise they derive the requested form from WCS, UTF-8, or MBS using the conversion layer and cache successful results. On Windows, the implementation prefers WCS as the stable intermediate because local multibyte encodings may be lossy; on POSIX it more often pivots through MBS and iconv/native locale conversion.

## Dependencies
- internal platform/config header: `archive_platform.h`
- libarchive internals: `archive_private.h`, `archive_endian.h`
- public/internal string contracts: `archive_string.h`
- normalization tables/helpers: `archive_string_composition.h`
- libc locale/string/wchar facilities
- optional platform conversion backends:
  - `iconv`
  - `nl_langinfo` / `locale_charset`
  - Windows `MultiByteToWideChar` / `WideCharToMultiByte`

## Integration points
- `struct archive` owns a linked list cache of `archive_string_conv` objects plus current locale/codepage metadata; format handlers request converters through this file rather than constructing them themselves.
- Readers and writers use `archive_strncpy_l()` and `archive_strncat_l()` to decode filenames, symlink targets, comments, and pax/header fields from archive-specific encodings.
- `archive_mstring` provides a common storage abstraction for archive entry names and textual metadata that may need UTF-8, locale MBS, and WCS views simultaneously.
- ZIP and other format code rely on best-effort conversion and normalization behavior here for cross-platform filename handling.

## Risks
- Conversion behavior is platform-dependent and branch-heavy. Windows, iconv-enabled POSIX, and fallback-only builds can produce materially different results for the same byte sequence.
- Best-effort paths deliberately substitute `?` or U+FFFD, which preserves progress but can silently lose information.
- Conversion objects are stateful and cached on `struct archive`; incorrect flag reuse or missed cleanup would affect unrelated archive operations.
- Unicode normalization is selectively injected based on charset direction and platform rules, especially on macOS. Small changes can alter filename equality semantics.
- The implementation mixes low-level encoding logic, OS-specific APIs, and higher-level `archive_mstring` policy in one file, increasing regression surface.
- Some allocation failures intentionally wipe the destination string (`archive_string_ensure()` calls `archive_string_free()` on failure), so callers that assume old contents survive would be wrong.

## Test/build signals
- Behavior depends on compile-time features such as `HAVE_ICONV`, `HAVE_MBRTOWC`, `HAVE_WCRTOMB`, `_WIN32`, and endianness detection paths.
- The existence of compatibility options like `SCONV_SET_OPT_UTF8_LIBARCHIVE2X`, normalization toggles, CP932/SJIS fallback logic, and UTF-16 special cases suggests long-tail regression coverage is important.
- High-value tests should cover:
  - geometric growth and append semantics for `archive_string`/`archive_wstring`
  - iconv vs best-effort fallback conversion
  - UTF-8 invalid sequence handling and replacement behavior
  - UTF-16BE/LE round-trips
  - Windows codepage conversions where applicable
  - `archive_mstring` lazy conversion and caching across MBS/UTF-8/WCS forms
  - normalization-sensitive filename comparisons on Apple-oriented paths
