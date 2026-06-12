# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/InputFile.ml

## Purpose
Tracks the current grammar input file and its contents so generated diagnostics can refer back to source text and stable file identities.

## Important APIs/data structures
`input_file` stores the filename and a monotonically increasing command-line index. Globals include `current_input_file` and optional `file_contents`. Key functions are `new_input_file`, `get_input_file`, `get_input_file_name`, `same_input_file`, `compare_input_files`, `with_file_contents`, and `chunk`.

## Control flow
`new_input_file` advances the global file identity. `with_file_contents` installs a file-content snapshot for the duration of a callback, then clears it to avoid leaks. `chunk` converts two `Lexing.position`s into a substring by slicing the currently installed contents.

## Dependencies
Uses `Stdcompat.compare`, `Lexing.position`, and standard string slicing.

## Integration points
Pairs naturally with `IO.read_whole_file` and `ErrorReports` to turn parser locations into human-facing source excerpts. Other Menhir passes can compare input files without depending on raw path equality.

## Risks
State is global and imperative, so nested or concurrent use would be fragile. `get_input_file` and `chunk` assume prior initialization and will assert-fail or raise if contents are absent or offsets are inconsistent.

## Test/build signals
No explicit tests. Signals come from correct source excerpts in diagnostics and stable ordering-sensitive behavior in consumers such as printers.
