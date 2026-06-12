# Research: sources/gcc/gcc/intl.h

## Purpose
`intl.h` is GCC’s lightweight internationalization facade. It centralizes the compile-time choice between real NLS/libintl support and stubbed no-op behavior, while exposing a stable interface for translation macros, locale initialization, quote-style globals, and width/indent helpers used by diagnostics.

## Important APIs/Data Structures
- Feature-selection macros:
  - `ENABLE_NLS` decides whether real gettext/libintl integration is active.
  - `HAVE_LOCALE_H` and `HAVE_SETLOCALE` control locale-header inclusion and a `setlocale` fallback macro.
- Public APIs under NLS:
  - `gcc_init_libintl()`
  - `gcc_gettext_width(const char *)`
- Stub APIs without NLS:
  - `textdomain`, `bindtextdomain`, and `gettext` become identity-style macros
  - `ngettext` routes to `fake_ngettext`
  - `gcc_init_libintl()` becomes a no-op
  - `gcc_gettext_width(s)` becomes `strlen(s)`
- Translation markers:
  - `_` for immediate translation
  - `N_` for deferred translation marking
  - `G_` for GCC diagnostic format strings
- Exported globals:
  - `open_quote`
  - `close_quote`
  - `locale_encoding`
  - `locale_utf8`
- `get_spaces(const char *)` is declared here as a helper for indentation aligned to translated string width.

## Control Flow
- All meaningful control flow is preprocessor-based.
- When `ENABLE_NLS` is enabled, callers get real function declarations and libintl integration.
- When `ENABLE_NLS` is disabled, the header rewrites the same public interface into harmless local stubs so callers do not need conditional code.
- Translation-marker macros allow call sites to signal whether translation happens now, later, or through GCC-specific diagnostic formatting rules.

## Dependencies
- Optionally includes `<locale.h>`.
- Under NLS it includes `<libintl.h>`.
- The non-NLS `gcc_gettext_width` macro relies on `strlen`, so includers must have the normal GCC system headers available through broader compilation context.
- Runtime definitions live in `intl.cc`.

## Integration Points
- Diagnostic and user-facing output code across GCC includes this header to remain agnostic about whether the compiler was configured with NLS support.
- `gcc_init_libintl()` is the entry point used during compiler startup to initialize locale-sensitive translation state.
- The exported quote and encoding globals are consumed by diagnostics that want locale-appropriate quoting and width calculations.

## Risks
- The header intentionally hides configuration complexity; callers may assume stronger i18n guarantees than the stubbed configuration actually provides.
- Because `_`, `N_`, and `G_` are macros, namespace conflicts or inclusion-order surprises are possible if other translation layers define similar markers.
- The no-NLS path reduces width computation to `strlen`, which is safe but can misestimate display width for multibyte text if such text appears despite NLS being disabled.

## Test/Build Signals
- Build-time behavior depends directly on configure-generated feature macros, so misconfiguration shows up quickly as missing declarations or incorrect macro substitutions.
- Both NLS and non-NLS builds are meaningful configurations; tests that inspect diagnostics, quoting, or spacing are the main signal that this abstraction still behaves correctly.
- Because most behavior is macro-based, regressions often appear as changed output formatting rather than hard failures.
