# Research: sources/gcc/gcc/c/c-errors.cc

## Purpose
`c-errors.cc` centralizes C frontend diagnostic helpers for standards-version compatibility warnings and a small keyword note facility. Its main role is to turn parser or semantic checks elsewhere in the C frontend into correctly classified diagnostics that respect `-pedantic` and the version-compatibility warning families for C90/C99/C11/C23/C2Y.

## Important APIs/data structures
- `bool pedwarn_c23(location_t, diagnostics::option_id, const char *, ...)`
- `bool pedwarn_c11(location_t, diagnostics::option_id, const char *, ...)`
- `bool pedwarn_c99(location_t, diagnostics::option_id, const char *, ...)`
- `bool pedwarn_c90(location_t, diagnostics::option_id, const char *, ...)`
- `void add_note_about_new_keyword(location_t, tree)`
- `diagnostics::diagnostic_info` is populated with `diagnostic_set_info` and emitted with `diagnostic_report_diagnostic`.
- `rich_location` anchors emitted diagnostics to `line_table` and the supplied `location_t`.
- Global option state drives behavior: `pedantic`, `flag_isoc2y`, `flag_isoc23`, `flag_isoc11`, `flag_isoc99`, `warn_c23_c2y_compat`, `warn_c11_c23_compat`, `warn_c99_c11_compat`, `warn_c90_c99_compat`.
- `get_std_for_keyword(tree)` maps `RID_FALSE`, `RID_TRUE`, and `RID_BOOL` spellings onto the standard mode string used by `add_note_about_new_keyword`.

## Control flow
Each `pedwarn_*` entry point follows the same broad pattern:
1. Build a `rich_location`.
2. Start varargs handling for the message template.
3. Prefer a version-specific compatibility warning if that warning class is explicitly enabled.
4. Suppress everything if the matching warning variable is exactly `0`, including pedwarn fallback.
5. Otherwise, if `-pedantic` is active and the current language mode predates the feature, emit a pedwarn under the caller-supplied option.
6. End varargs and return whether a diagnostic was reported.

The differences are in policy:
- `pedwarn_c23` and `pedwarn_c99` always switch to the dedicated compatibility option when it is enabled.
- `pedwarn_c11` has an extra path for callers that pass a more specific warning option than `OPT_Wpedantic` or `OPT_Wc11_c23_compat`; that path emits under the supplied option rather than forcing the compatibility option.
- `pedwarn_c90` first checks whether the supplied specific warning option has its own controlling flag. If that option is disabled it exits early; if enabled it emits immediately and skips the generic compat logic. Only if the specific option is `OPT_Wpedantic` or neutral does it fall back to `-Wc90-c99-compat` / pedantic handling.

`add_note_about_new_keyword` is a thin wrapper: it asserts the argument is an identifier node, asks `get_std_for_keyword` which `-std=` switch first reserves the token, and emits an `inform` note.

## Dependencies
- Frontend tree and keyword metadata from `c-tree.h`, especially `C_RID_CODE`, `IDENTIFIER_POINTER`, and `tree`.
- Option identifiers and flag lookup from `opts.h`.
- Core diagnostics infrastructure from GCC headers included transitively via `config.h`, `system.h`, `coretypes.h`, and `tm.h`.
- Global diagnostic context `global_dc` and `line_table`.

## Integration points
- Parser, semantic-analysis, and folding code can call `pedwarn_c90/c99/c11/c23` when they detect constructs that are valid in newer standards but questionable in older modes.
- The return value allows callers to know whether a warning was emitted, which can matter for follow-up notes or throttling repeated diagnostics.
- `add_note_about_new_keyword` is intended to complement parse errors or warnings about identifiers that become reserved words in newer C modes.

## Risks
- The helpers depend on global option variables and exact tri-state semantics (`>0`, `0`, `<0`), so callers can get surprising suppression behavior if they assume `-pedantic` always wins.
- `pedwarn_c11` has intentionally different option routing from the other helpers; a caller that passes the wrong `option_id` could accidentally reclassify a diagnostic.
- `get_std_for_keyword` is intentionally narrow and assumes only the listed keyword RIDs reach it; unexpected tokens trigger `gcc_unreachable()`.
- Because messages are varargs-based, format/argument mismatches would only be caught by compiler checking rather than type-safe wrappers.

## Test/build signals
- The file is small, standalone, and contains no selftests or build-only registration hooks.
- Build signal comes from successful linkage against GCC diagnostics and options infrastructure.
- Behavioral signal should come from frontend tests that compile the same construct under multiple `-std=` modes with combinations of `-pedantic`, `-Wc90-c99-compat`, `-Wc99-c11-compat`, `-Wc11-c23-compat`, and `-Wc23-c2y-compat`.
- The keyword note path should be exercised by tests that intentionally use `bool`, `_Bool`, `true`, or `false` in older modes and inspect the note text referencing the expected `-std=` switch.
