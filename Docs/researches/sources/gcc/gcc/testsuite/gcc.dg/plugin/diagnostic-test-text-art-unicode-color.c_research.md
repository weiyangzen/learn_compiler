# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-text-art-unicode-color.c

## Purpose
- Checks diagram emission under `-fdiagnostics-text-art-charset=unicode`.
- The translation unit is intentionally trivial because the plugin emits diagrams at load time rather than in response to user code.

## Important APIs/Data Structures
- There is no meaningful source API beyond `int non_empty;`; the real payload is the embedded multiline diagram expectations.
- Important formatter knobs are `-fdiagnostics-text-art-charset=unicode` and `-fdiagnostics-color=always` where applicable.

## Control Flow
- When GCC loads the plugin, it emits four diagrams immediately: a tiny canvas, a chessboard, a double-width-character box, and an IPv4-header table.
- DejaGnu then compares the emitted text-art against the embedded blocks, or expects silence for the `none` charset case.

## Dependencies
- Depends on `diagnostic_plugin_test_text_art.cc` and GCC diagram-rendering support.
- Colorized variants also depend on ANSI escape emission remaining enabled under `-fdiagnostics-color=always`.

## Integration Points
- Each file is a formatter-specific harness for `diagnostic_plugin_test_text_art.cc`.
- Together they partition behavior across ASCII rendering, Unicode box drawing, color escapes, and total suppression.

## Risks
- Unicode width handling and color escapes are environment-sensitive areas that can regress independently of the core diagram logic.
- Large multiline outputs make whitespace changes noisy.

## Test/Build Signals
- All files are driven entirely by `dg-additional-options` and multiline output blocks.
- The output variants pass only if all emitted diagrams match the expected text art exactly.
