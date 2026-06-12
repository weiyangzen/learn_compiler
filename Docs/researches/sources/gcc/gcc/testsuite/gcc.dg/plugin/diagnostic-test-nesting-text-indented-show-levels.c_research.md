# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-nesting-text-indented-show-levels.c

## Purpose
- Exercises how the nesting plugin output is rendered in text output with explicit nesting levels.
- The trigger program is always a simple `foo ();` call that the plugin expands into one error, three child notes, and nine grandchild notes.

## Important APIs/Data Structures
- The important source-side trigger is `foo`, which `diagnostic_plugin_test_nesting.cc` treats as the request to emit nested diagnostics.
- The nesting prefixes include numeric levels as well as indentation.

## Control Flow
- Compilation reaches `foo`, the plugin opens one diagnostic group, emits the top-level error, and then emits nested `inform` notes across two levels.
- DejaGnu either matches the textual tree directly or dispatches to a format-specific Python validator.

## Dependencies
- Depends on `diagnostic_plugin_test_nesting.cc` and on formatter settings such as `-fdiagnostics-show-nesting`, `-fdiagnostics-add-output=sarif`, or `-fdiagnostics-text-art-charset=unicode`.
- Formatted variants also depend on the shared testsuite helper modules used by pytest.

## Integration Points
- All of these files are consumers of `diagnostic_plugin_test_nesting.cc`; they vary only in the selected output backend and display options.
- Verification stays inline via `dg-error`, `dg-message`, and multiline output blocks.

## Risks
- Any change to note ordering, grouping, or nesting indentation can invalidate the expectations.
- The harnesses assume one trigger call and one root diagnostic group.

## Test/Build Signals
- The root expected error is always `top-level error`.
- No external validator runs for this variant.
