# Research: sources/gcc/gcc/substring-locations.cc

## Purpose
`substring-locations.cc` implements deferred source-location recovery for substrings inside string literals and uses that information to emit richer diagnostics for format strings. The file focuses on turning a coarse string-literal location into a precise highlighted substring only when a warning actually needs it.

## Important APIs/Data Structures
- `format_string_diagnostic_t` is the main emitted-diagnostic helper.
- `emit_warning_n_va`, `emit_warning_va`, `emit_warning`, and `emit_warning_n` wrap GCC diagnostics and optionally attach substring ranges, parameter ranges, labels, and fix-it replacements.
- `substring_loc::get_location` delegates substring resolution to `lang_hooks.get_substring_location`.
- Static color constants `highlight_color_format_string` and `highlight_color_param` select visual highlighting classes for primary and secondary ranges.

## Control Flow
- Diagnostic emission flows through `emit_warning_n_va`. It asks `substring_loc` for the precise substring location, computes the full string range and substring range, and classifies the result into three cases: substring inside the string range, substring available but outside the main range, or substring unavailable.
- The chosen case determines the primary location. Case 1 uses the substring itself; case 2 warns on the whole format string and later emits an `inform` note at the substring definition site; case 3 falls back to the whole-string location.
- If a parameter location is available, it is attached as a secondary highlighted range. If a corrected substring is supplied and the substring is precise enough, a fix-it replacement is added.
- `emit_warning_va`, `emit_warning`, and `emit_warning_n` are small wrappers that manage `va_list` setup and forward into `emit_warning_n_va`.

## Dependencies
- Diagnostic infrastructure: `diagnostic.h`, `gcc-rich-location.h`, `diagnostic-highlight-colors.h`, and `intl.h` for pluralized messages.
- Tree and frontend hooks: `tree.h`, `langhooks.h`, and `substring-locations.h`.
- `cpplib.h` is involved because frontend substring resolution can reparse source strings.

## Integration Points
- Format-checking diagnostics can construct `format_string_diagnostic_t` and get consistent warning/note/fix-it behavior without implementing location fallback themselves.
- Actual substring resolution is frontend-specific and delegated through `lang_hooks`, keeping this file generic across languages.
- The code plugs directly into GCC's global diagnostic context (`global_dc`) and rich-location machinery.

## Risks
- Precision depends entirely on the language hook. If it cannot recover substring coordinates, diagnostics gracefully degrade but lose the best highlighting.
- Case 2 shows that macro-expanded or concatenated strings can place the precise substring outside the apparent format-string range, which complicates user-facing notes and fix-its.
- Any mismatch between substring range computation and fix-it replacement boundaries would produce misleading edits.

## Test/Build Signals
- The main validation signal is diagnostic behavior: warnings should select the right primary range, attach parameter ranges, and emit note/fix-it follow-ups only in appropriate cases.
- The code uses normal GCC rich diagnostic primitives, so integration tests around `-Wformat` style warnings are the likely coverage path rather than standalone tests in this file.
