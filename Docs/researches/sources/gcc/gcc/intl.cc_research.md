# Research: sources/gcc/gcc/intl.cc

## Purpose
`intl.cc` implements GCC’s runtime internationalization helpers declared in `intl.h`. It initializes locale and gettext state, chooses locale-sensitive diagnostic quote characters, records the active encoding, estimates translated string display width, provides a no-NLS plural-selection fallback, and builds padding strings aligned to translated message widths.

## Important APIs/Data Structures
- Global state:
  - `open_quote` and `close_quote` default to ASCII `'`
  - `locale_encoding` starts as `NULL`
  - `locale_utf8` starts as `false`
- Primary functions:
  - `gcc_init_libintl()` initializes locale, gettext domain binding, quotes, and encoding metadata when `ENABLE_NLS` is set.
  - `gcc_gettext_width()` returns the display width of a translated string. It uses `mbstowcs` plus `wcswidth` when available, otherwise falls back to `strlen`.
  - `fake_ngettext()` is the non-NLS singular/plural selector.
  - `get_spaces()` returns a newly allocated string of spaces whose length matches the computed width of an already translated string.

## Control Flow
- `gcc_init_libintl()`:
  - sets locale categories with `setlocale`, preferring `LC_CTYPE` plus `LC_MESSAGES` when available and falling back to `LC_ALL`
  - binds and selects the `"gcc"` text domain
  - translates the canonical opening and closing quote markers
  - if `nl_langinfo(CODESET)` exists, captures the locale encoding and marks `locale_utf8` for `utf-8` or `utf8`
  - if translation left quotes unchanged as ASCII grave/apostrophe, rewrites them to ASCII apostrophe pair by default, or to UTF-8 curly quotes when the locale encoding is UTF-8
- `gcc_gettext_width()` has two compile-time implementations:
  - wide-character aware width computation with `mbstowcs` and `wcswidth`
  - simple byte-length fallback when the wide-character path is unavailable
- `fake_ngettext()` is a minimal runtime branch on `n == 1UL`.
- `get_spaces()` calls `gcc_gettext_width()`, allocates `len + 1`, fills spaces, and NUL-terminates the result.

## Dependencies
- Includes `config.h`, `system.h`, `coretypes.h`, and `intl.h`.
- Optionally includes `<langinfo.h>` and `<wchar.h>` depending on feature macros.
- Uses GCC allocation helpers such as `XALLOCAVEC` and `XNEWVEC`.
- Relies on `LOCALEDIR`, gettext/libintl APIs, `setlocale`, `nl_langinfo`, `mbstowcs`, and `wcswidth` when those features are configured in.

## Integration Points
- Compiler startup calls `gcc_init_libintl()` to configure translation behavior before diagnostics are emitted.
- Diagnostics use `open_quote`, `close_quote`, and `get_spaces()` to produce localized, aligned output.
- Any code formatting translated multi-line text can use `gcc_gettext_width()` or `get_spaces()` instead of assuming byte length.
- The no-NLS plural fallback lets the rest of GCC keep using `ngettext`-style semantics through the header macros.

## Risks
- Width estimation depends on platform support. The fallback to `strlen` is conservative but not display-accurate for multibyte or full-width characters.
- `gcc_init_libintl()` mutates global state, so callers must initialize it before relying on quote or encoding globals.
- Quote selection intentionally rewrites untranslated backtick/apostrophe pairs; if a locale or terminal has unusual rendering behavior, output may still be suboptimal.
- `get_spaces()` allocates memory for every call and requires the caller to free it, so misuse can leak.

## Test/Build Signals
- Build behavior is configuration-sensitive: `ENABLE_NLS`, `HAVE_LANGINFO_CODESET`, and the wide-character feature macros all change compiled code shape.
- Output-format tests for diagnostics, pluralization, indentation, and locale-sensitive quoting are the main validation signals.
- The code has straightforward control flow, so most bugs would surface as formatting regressions or locale-specific output mismatches rather than crashes.
