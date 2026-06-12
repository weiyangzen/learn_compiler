# Research: sources/gcc/gcc/d/d-diagnostic.cc

## Purpose
This file adapts DMD frontend diagnostics to GCC's diagnostic engine. It rewrites D-style format strings, handles quoting conventions, maps D error kinds to GCC diagnostic kinds, respects gagging/warning/deprecation policies, and emits both located and verbatim messages.

## Important APIs/data structures
- `expand_d_format(const char *format)`: rewrites DMD-specific formatting extensions into forms GCC pretty printers understand.
- `escape_d_format(const char *format)`: escapes `%` and backticks before expansion.
- `d_diagnostic_report_diagnostic(...)`: common emission path to GCC diagnostics or verbatim pretty-printer output.
- `vreportDiagnostic(...)`: main frontend diagnostic entry point that updates global error/warning counters.
- `vsupplementalDiagnostic(...)`: emits follow-up notes without changing counters.
- `fatal()`: terminates compilation with `FATAL_EXIT_CODE`.
- Uses DMD globals such as `global.errors`, `global.gag`, `global.params.useWarnings`, and `global.params.useDeprecated`.

## Control flow
Format strings from the frontend are first escaped, then expanded. Backtick-quoted text is translated into GCC quoted spans, unsupported padding/left-justify flags are stripped, and `%X` is rewritten to `%x`. `vreportDiagnostic()` classifies the diagnostic by `ErrorKind`, updates error/warning/gag counters, short-circuits suppressed categories, and constructs an optional prefixed format string. It then hands off to `d_diagnostic_report_diagnostic()`, which either emits a located GCC diagnostic with `rich_location` or prints verbatim text directly to the reference pretty printer when locationless messages are requested.

## Dependencies
- DMD globals and error enums from `dmd/globals.h` and `dmd/errors.h`.
- GCC diagnostic and option infrastructure from `tree.h`, `options.h`, and `diagnostic.h`.
- Local source-location conversion via `make_location_t()` from `d-codegen.cc` through `d-tree.h`.

## Integration points
- Serves as the backend implementation behind DMD's diagnostic callbacks for errors, warnings, deprecations, notes, messages, and tips.
- Feeds GCC's global diagnostic context `global_dc`, so messages integrate with normal GCC caret reporting and option IDs.

## Risks
- Format rewriting is custom and assumes DMD format-string conventions; malformed strings hit `gcc_unreachable()`.
- Suppression and gagging logic is stateful and tied to frontend global counters; mistakes here distort build success/failure accounting.
- Prefix concatenation relies on escaping rules being correct; otherwise GCC's format printer may misinterpret frontend text.

## Test/build signals
- Frontend diagnostic output formatting, caret behavior, gagged error handling, and deprecation/warning promotion behavior all route through this file.
- Fatal compile-stop behavior after unrecoverable errors ends in `fatal()`.
