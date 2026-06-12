# Research: sources/autoconf/build-aux/useless-if-before-free

## Purpose

`useless-if-before-free` detects C code patterns like `if (p) free (p);` that are semantically redundant because `free(NULL)` is already valid. It is a lint-style maintainer helper used to find cleanup opportunities in C code.

## Important APIs/Data Structures

The main helpers are `usage` and `is_NULL`. Option state includes `list` and `@name`, where `@name` defaults to `free` but can be extended with additional free-like function names. The central data structure is the compiled regular expression built from that name list and the record-oriented input strategy `$/ = '"'`, which reads chunks up to double quotes to reduce memory while still scanning across semicolon-level text.

## Control Flow

The script parses `--help`, `--version`, `--list`, and repeated `--name` options, then requires at least one file. For each file it opens the input and scans chunk by chunk, quickly skipping chunks without the token `if`. It uses a regex to detect `if (...) free_like(...);` or braced equivalents, captures both the tested expression and the freed operand, and normalizes whitespace before comparing them. It accepts either `if (p)`, `if (p != 0)`, `if (0 != p)`, `if (p != NULL)`, or equivalent `nullptr` tests. On a match it either prints the filename with NUL termination in list mode or prints the file and matched snippet. Exit status 0 means at least one match, 1 means no match, and 2 means an error.

## Dependencies

It depends on Perl modules `Getopt::Long` and standard regex support. The script does not parse C syntax fully; it relies on textual pattern matching over source files.

## Integration Points

This is part of the imported `build-aux` maintainer toolbox and is likely consumed by lint-style maintainer checks rather than by end-user builds. The commented examples at the end show how it can be combined with `git ls-files`, `xargs`, and Perl one-liners to both detect and mechanically remove the redundant tests.

## Risks

Because it is regex-based, it can miss stylistic variants or produce false positives in pathological formatting contexts. It intentionally does not attempt automatic rewriting by default, and the embedded examples warn about cases followed by `else`, where naive removal would be wrong. The nonstandard record separator also makes line-number reporting impractical.

## Test/Build Signals

Its exit-code contract is the main signal: 0 for matches, 1 for none, 2 for errors. In maintainer use, the printed snippets or NUL-delimited filenames provide actionable outputs for follow-up tooling. Failures to open files are reported explicitly and also upgrade the exit status to error.
