# Research: sources/gcc/contrib/dg-lint/dg-lint

## Purpose
`dg-lint` is a Python command-line linter for GCC DejaGnu test directives. It scans files or directory trees, validates directive spelling and placement against a curated directive set, and emits structured diagnostics through `libgdiagnostics`.

## Important APIs/Data Structures
The global `KNOWN_DIRECTIVES` set encodes recognized `dg-*` directives across GCC testing domains. `Directive` captures one directive occurrence plus source spans, `FileState` groups directives seen in a file, and `Context` owns a `libgdiagnostics.Manager`, file-count stats, and all reporting helpers. Diagnostics are built through chained `Diagnostic` objects from `libgdiagnostics`.

## Control Flow
`main()` parses input paths and optional `-fdiagnostics-add-output` sink specs, then walks files recursively unless `skip_file()` filters them out. `Context.check_file()` iterates lines, `check_line()` extracts directives or suspicious near-misses with regexes, and `on_directive()` validates names and ordering, especially the `dg-do` after `dg-require*` rule. Warnings and notes are emitted with source ranges and optional fix-it replacements, then `report_stats()` prints the number of files checked.

## Dependencies
The script uses standard-library modules `argparse`, `difflib`, `os`, `pathlib`, `re`, and `sys`, plus the sibling `libgdiagnostics` Python binding. It therefore also depends indirectly on `libgdiagnostics.so` being available at runtime.

## Integration Points
It is intended for test-suite maintenance workflows, either pointed at individual test files or whole trees. Because it exposes `-fdiagnostics-add-output`, it can feed extra diagnostics sinks such as SARIF-like outputs managed by `libgdiagnostics`.

## Risks
Directive parsing is regex-based and intentionally limited to forms matching `dg.exp`; unusual multiline or generated forms may be missed. The tool currently swallows `UnicodeDecodeError` and simply skips those files. A `TODO` explicitly notes the lack of unit tests, so behavioral coverage depends on manual runs and fixture files.

## Test/Build Signals
The adjacent fixture files `test-1.c` and `test-2.c` act as intent signals for expected bad spellings and ordering mistakes. Runtime signals come from `libgdiagnostics` output and the final note reporting how many files were checked.
