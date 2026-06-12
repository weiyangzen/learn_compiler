# Research: sources/gcc/gcc/cp/gen-cxxapi-file.py

## Purpose
`gen-cxxapi-file.py` is a small code-generation utility that reads a CSV describing standard-library symbols and emits either a C++ module export file for `std` or a gperf input table used for missing-`std::` name hints.

## Important APIs/Data Structures
- `print_condition(prev, e)`: tracks optional per-row `#if` guards while streaming output.
- `export(script, content)`: emits the `export module std;` source and `export using std::...;` lines.
- `hints(script, content)`: emits the gperf input defining `std_name_hint_lookup` and `std_name_hint` entries.
- `remove_comment(f)`: filters comment lines from the CSV input.
- `modes` dispatch table: maps mode names (`export`, `hints`) to generator functions.
- `main(argv)`: CLI argument parsing, mode validation, file reading, and generator invocation.

## Control Flow
- `main` expects `SCRIPT MODE CSVFILE`. It validates argument count and mode membership in `modes`, then opens the CSV file and streams rows through `remove_comment`.
- CSV rows are parsed with `csv.reader`, sorted, and passed to the selected generator along with the basename of the script.
- In `export`, the script first prints a fixed preamble enforcing the required C++ version and setting up `export module std;`, `import <bits/stdc++.h>;`, and exported global `operator new/delete` symbols.
- It then iterates the sorted CSV rows, grouping by header name. For rows whose third column is nonzero, it emits a header comment, optional `#if`/`#endif` conditionals via `print_condition`, and `export using std::<symbol>;`.
- In `hints`, the script prints a gperf header and the `std_name_hint` struct definition, then iterates grouped rows. For rows whose fourth column is not `"no"`, it emits one gperf entry line containing the symbol name, owning header, and minimum dialect enum.
- Error handling is minimal and explicit: unknown modes call `usage`, missing files and permission failures print a short message and exit with status 1.

## Dependencies
- Standard Python libraries only: `csv`, `os`, `time`, and `sys` in the entrypoint.
- Input contract is a CSV with five logical columns: header, symbol name, export flag, hint dialect, and optional preprocessor condition.

## Integration Points
- Generates source artifacts consumed elsewhere in the GCC C++ frontend and standard-module support flow.
- The `export` mode feeds the standard library module surface definition.
- The `hints` mode feeds gperf-based lookup tables used by diagnostics that suggest `std::` names and relevant headers.
- Output embeds the invoking script basename and current year, so builds/regeneration flows can trace provenance.

## Risks
- The script relies on positional CSV columns with little validation; malformed rows can produce broken generated code or runtime exceptions.
- `remove_comment` indexes `row[0]` after stripping, so a blank line in the CSV would raise an exception unless upstream inputs avoid it.
- Sorting raw CSV rows lexicographically is simple but couples output stability to the exact textual representation of fields.
- Generated output assumes fixed library internals such as `<bits/stdc++.h>` and the `enum cxx_dialect` names used in the hints table.

## Test/Build Signals
- The file banner explicitly says it generates GCC source files, so it is part of the source-generation pipeline rather than normal compilation.
- The two modes target build artifacts with strict syntax requirements: a compilable module interface and a valid gperf input file.
- Because the output includes the current year via `time.strftime('%Y')`, regeneration diffs are expected over time even when symbol content is unchanged.
