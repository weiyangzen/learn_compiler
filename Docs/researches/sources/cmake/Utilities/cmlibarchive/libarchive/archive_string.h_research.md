# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_string.h

## Purpose
This header declares libarchive's internal string subsystem API. It defines the reusable narrow-string, wide-string, charset-conversion, and multistring abstractions that format handlers and entry code use to manage textual metadata without depending directly on raw `malloc` buffers or ad hoc conversion logic.

## Important APIs/data structures
- `struct archive_string`: resizable byte string with explicit `s`, `length`, and `buffer_length`.
- `struct archive_wstring`: parallel wide-character form with the same ownership model.
- `struct archive_string_conv`: opaque conversion handle implemented in `archive_string.c`.
- `struct archive_mstring`: container that can cache MBS, UTF-8, WCS, and converted-in-locale representations plus a validity bitmap.
- Initialization and copy/reset macros:
  - `archive_string_init()`
  - `archive_string_copy()`, `archive_wstring_copy()`
  - `archive_strcpy()`, `archive_wstrcpy()`, `archive_strcpy_l()`
  - `archive_strncpy()`, `archive_wstrncpy()`
  - `archive_strlen()`
  - `archive_string_empty()`, `archive_wstring_empty()`
- Dynamic string operations:
  - `archive_strappend_char()`, `archive_wstrappend_wchar()`
  - `archive_array_append()`
  - `archive_string_concat()`, `archive_wstring_concat()`
  - `archive_string_ensure()`, `archive_wstring_ensure()`
  - `archive_strncat()`, `archive_wstrncat()`
  - `archive_strcat()`, `archive_wstrcat()`
  - `archive_string_free()`, `archive_wstring_free()`
  - `archive_string_vsprintf()`, `archive_string_sprintf()`
  - `archive_string_dirname()`
- Conversion APIs:
  - `archive_string_append_from_wcs()`
  - `archive_wstring_append_from_mbs()`
  - `archive_string_conversion_to_charset()`
  - `archive_string_conversion_from_charset()`
  - `archive_string_default_conversion_for_read()`
  - `archive_string_default_conversion_for_write()`
  - `archive_string_conversion_free()`
  - `archive_string_conversion_charset_name()`
  - `archive_string_conversion_set_opt()`
  - `archive_strncpy_l()`, `archive_strncat_l()`
- Multistring APIs:
  - `archive_mstring_clean()`, `archive_mstring_copy()`
  - `archive_mstring_get_mbs()`, `archive_mstring_get_utf8()`, `archive_mstring_get_wcs()`, `archive_mstring_get_mbs_l()`
  - `archive_mstring_copy_mbs[_len][_l]()`, `archive_mstring_copy_utf8()`, `archive_mstring_copy_wcs[_len]()`
  - `archive_mstring_update_utf8()`

## Control flow
As a header, this file does not execute logic, but it defines the contract that callers follow. The typical usage pattern is:

1. Initialize an `archive_string` or `archive_wstring` with `archive_string_init()`.
2. Build or copy contents through append/copy helpers, letting the implementation manage capacity.
3. When input bytes require charset handling, obtain an `archive_string_conv` from the conversion factory functions and route writes through `archive_strncpy_l()` / `archive_strncat_l()`.
4. For metadata that may need multiple textual views, store it in `archive_mstring` and request MBS/UTF-8/WCS lazily through the getter APIs.
5. Release owned storage with `archive_string_free()`, `archive_wstring_free()`, `archive_mstring_clean()`, and archive-wide `archive_string_conversion_free()`.

The macros also encode policy: many “copy” operations are implemented as reset-then-concatenate, and emptying a string resets logical length without necessarily freeing capacity.

## Dependencies
- guarded as an internal-only libarchive header via `__LIBARCHIVE_BUILD` / `__LIBARCHIVE_TEST`
- standard headers for varargs, `size_t`, `wchar_t`, and C string helpers
- `archive.h` for archive types and `__LA_PRINTF` annotations
- implementation dependency on `archive_string.c` for all non-macro behavior

## Integration points
- Included by internal libarchive components that need dynamically sized text buffers or portable filename conversion.
- Serves as the public contract between format-specific code such as ZIP readers and the shared string/conversion implementation in `archive_string.c`.
- `archive_mstring` is a common interchange structure for archive entry name storage across the codebase.
- Conversion-option macros (`SCONV_SET_OPT_*`) let higher-level format handlers request special compatibility or normalization behavior without knowing implementation details.

## Risks
- This header exposes a large surface area of mutating helpers and macros; misuse is easy if callers do not understand ownership, reset semantics, or locale-conversion behavior.
- Several APIs have “internal only” assumptions and can terminate on OOM indirectly through implementation helpers, so they are not general-purpose safe string wrappers.
- Macro-based copy/reset helpers hide side effects such as zeroing `length` before append, which matters if callers pass aliased objects or expressions with side effects.
- The API shape encourages cross-platform conversion through opaque `archive_string_conv` objects, but actual behavior still varies significantly by build platform and available backends.

## Test/build signals
- The internal-only guard indicates this API is intended to be validated through libarchive's own tests rather than external consumers.
- The separation between declarations here and heavy platform branching in `archive_string.c` means build coverage must exercise multiple feature configurations, not just one default platform.
- Useful verification targets are compile checks for all declaration sites, macro call sites in format handlers, and runtime tests around `archive_mstring` plus locale conversion APIs.
