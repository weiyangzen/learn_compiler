# Research: sources/gcc/contrib/unicode/utf8-dump.py

## Purpose
This utility dumps a UTF-8 text file in a GCC-diagnostic-like annotated form, showing original lines alongside per-character Unicode code points, UTF-8 byte sequences, names, and printable renderings. It is a debugging aid for bidi and non-ASCII text issues.

## Important APIs/data structures
Its main helpers are `get_name(ch)`, `get_printable(ch)`, and `dump_file(f_in)`. There are no persistent data structures beyond transient line and character formatting strings.

## Control flow
The script opens the path in `sys.argv[1]`, iterates line by line, prints a numbered logical line, then iterates each character in that line and prints an annotation row. `get_name` falls back for unnamed characters and line feeds, while `get_printable` classifies control, format-control, and separator categories specially.

## Dependencies
It depends on `sys` and Python's `unicodedata`. The emitted semantics therefore follow the Unicode database version built into the interpreter.

## Integration points
This is a developer-facing tool rather than part of the compiler build graph. It is especially useful when validating files that trigger diagnostics involving invisible characters, separators, or bidirectional ordering.

## Risks
Argument validation is minimal: missing arguments or unreadable files simply raise standard Python exceptions. The file is opened in text mode with default decoding assumptions, so malformed UTF-8 or locale-driven decoding mismatches will fail before any diagnostic dump is produced.

## Test/build signals
There is no dedicated test harness in this file. A successful run produces a stable, human-readable dump, and the script's usefulness can be validated quickly by pointing it at a known UTF-8 file containing control, separator, and non-ASCII characters.
