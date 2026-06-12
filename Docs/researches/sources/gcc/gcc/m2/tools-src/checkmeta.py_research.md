# Research: sources/gcc/gcc/m2/tools-src/checkmeta.py

## Purpose
Performs a lightweight static check over Modula-2 `.mod` and `.bnf` files to catch malformed positional format-specifier usage inside `Meta(...)` strings.

## Important APIs/data structures
- Directory walker `visit_dir`.
- Validators `check_format_spec`, `search_format`, `check_string_quote`, `check_string`, and `check_meta_spec`.
- CLI functions `handle_arguments` and `main`.
- Global `exit_code` records whether any file failed validation.

## Control flow
- `main` parses `--srcdir`, scans `.mod` and `.bnf` files in that directory, and exits with the accumulated status.
- `check_meta_spec` reads each file line by line, looks for lines mentioning `Meta`, and inspects the relevant string content on that line and the following extra line.
- Nested helpers search for `{...}` fragments and verify that position digits appear before the format specifier rather than after it.

## Dependencies
- Uses `argparse`, `os`, `pathlib`, and `sys`.
- Assumes a narrow text pattern for how `Meta(...)` calls and quoted strings are laid out.

## Integration points
- Fits into source-quality checks for GNU Modula-2 grammar and module files before generation or compilation.

## Risks
- The parser is intentionally shallow: it does not tokenize Modula-2, so multiline or escaped-string edge cases can be missed.
- `visit_dir` only scans one directory level and does not recurse.
- The format checker only understands a small subset of specifier syntax.

## Test/build signals
- The script's own exit code is the main signal for CI or maintainer use.
- Good validation coverage would include known-good and known-bad `Meta` examples in `.mod` and `.bnf` files.
