# Research: sources/coccinelle/parsing_cocci/cocci_args.ml

## Purpose
`cocci_args.ml` extracts embedded `spatch` command-line arguments from `.cocci` files referenced on the command line. It lets semantic patch files contribute additional arguments through `#spatch ...` lines.

## Important APIs/Data Structures
The public API is `read_args`, backed by helper functions `get_cocci_files`, `read_arg_line`, and `read_cocci_args`. The code mostly manipulates `string list` values, but `read_arg_line` effectively implements a tiny shell-like tokenizer with quote-state booleans and a mutable current-argument accumulator.

## Control Flow
`read_args` first discovers candidate `.cocci` files from the passed argument list, handling direct filenames plus `--cocci-file`, `--sp-file`, and `--test` syntaxes. It then opens each file, scans for lines beginning with `#spatch`, trims the prefix, tokenizes the remainder with quote handling, and flattens all discovered arguments into one list. Errors are minimal: missing `--test` files print to stderr, while unmatched quotes raise `Failure`.

## Dependencies
The file uses `Sys.file_exists`, standard channel I/O, `Printf`, and `Stdcompat.String.trim`. It does not depend directly on the AST modules from this subset, which makes it one of the more standalone utilities in `parsing_cocci`.

## Integration Points
This module belongs at the command-line preprocessing layer, before semantic patch parsing proper. It can be combined with `command_line.ml`, which rewrites `-sp/--sp` inline patch text into a temporary file, while `cocci_args.ml` enriches the overall argument vector from file contents.

## Risks
The tokenizer is intentionally lightweight and does not try to emulate a full shell. Escaping rules are limited to backslash before quotes, and the code assumes non-empty lines when checking the last character, which would be fragile if `read_arg_line` were called with an empty string directly. The `.cocci` file discovery logic also documents its own assumption that options are not nested as arguments to other options.

## Test/Build Signals
There are no tests in the file, but the comment and implementation strongly suggest cases worth covering: quoted arguments, escaped quotes, multiple `#spatch` lines, `--test` fallback resolution, and malformed unmatched quotes. Build-wise, the module is lightweight and mostly depends on standard-library behavior.
