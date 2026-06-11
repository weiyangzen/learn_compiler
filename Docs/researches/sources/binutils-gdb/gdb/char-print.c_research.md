# Research: sources/binutils-gdb/gdb/char-print.c

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/char-print.c`
- Purpose: implements `wchar_printer`, a reusable character/string literal printer that converts target bytes to printable escaped host text.
- Important symbols:
  - `wchar_printer::printable`, `printable_and_convertible`: decide when to emit raw chars vs escapes, including hex-escape follow-on hazards.
  - `print_char`, `print_escape`: emit C-like escape syntax.
  - `get_default_encoding`: infers charset from target type width/name/endianness.
  - `print(int c, ui_file*)`: prints a single quoted character literal.
  - `count_next_character`, `print_converted_chars_to_obstack`, `print(stream,string,...)`: convert strings via `wchar_iterator`, collapse repeats, handle incomplete sequences, and append ellipses.
- Dependencies: uses `wchar_iterator`, charset conversion, type packing/extraction, value print options, and wide-character helpers.
- Integration role: provides a lower-level literal-printing primitive that language code can reuse instead of reimplementing escaping/charset logic.
- Risks:
  - Repeat compression and truncation depend on user print options and on conversion results; behavior around invalid/incomplete multibyte sequences is intentionally lossy but user-visible.
  - `printable_and_convertible` assumes UTF-8 host encoding is always convertible and otherwise probes `wcrtomb`; that is pragmatic, not exhaustive.
- Study notes: this file separates “classification” from “emission” cleanly. The second `print` method is the more complex one and is the best starting point.
