# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_text_art.cc

## Purpose
- Exercises GCC text-art diagram emission by constructing several diagrams entirely inside `plugin_init`.
- Covers both freeform canvas drawing and table-to-canvas conversion, including Unicode, color, and double-width character cases.

## Important APIs/Data Structures
- Important APIs are `text_art::canvas`, `text_art::table`, `style_manager`, `styled_unichar`, `styled_string`, `diagnostics::diagram`, and `global_dc->emit_diagram`.
- Scenario builders are `test_abc`, `test_chessboard`, `test_double_width_chars`, and `test_ipv4_header`.

## Control Flow
- `plugin_init` version-checks GCC and immediately calls `show_diagrams` without registering a pass.
- Each helper builds an in-memory diagram and `emit_canvas` or `emit_table` hands it to the diagnostic context for formatted output.

## Dependencies
- Depends on text-art and diagnostics-diagram headers rather than on GIMPLE or tree APIs.
- Table rendering also depends on `global_dc->get_diagram_theme()` returning a theme.

## Integration Points
- Direct producer for the five `diagnostic-test-text-art-*` harnesses.
- Because it emits during initialization, the harnesses only need a non-empty translation unit to force plugin loading.

## Risks
- Theme availability and character-width handling are external sensitivities that can alter output without code changes here.
- Large emitted diagrams make diffs noisy when rendering shifts.

## Test/Build Signals
- Contains `/* { dg-options "-O" } */` and no registered pass.
- Operational success is four diagrams emitted at load time, with harnesses checking ASCII, Unicode, color, and suppression modes.
