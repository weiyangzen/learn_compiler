# Research: sources/binutils-gdb/gdb/char-print.h

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/char-print.h`
- Purpose: declares wide-character backed printing helpers for character and string literal display.
- Important symbols:
  - `obstack_wide_file`: `ui_file` adapter that writes `gdb_wchar_t` data into an obstack.
  - `wchar_printer`: configurable printer for quoted characters/strings with overridable `printable`, `print_char`, and `print_escape`.
  - nested `converted_character`: stores per-iteration converted chars, original bytes, result state, and repeat count.
- Dependencies: `gdb_wchar.h`, `gdbtypes.h`, `ui-file.h`, `charset.h`, obstack support.
- Integration role: abstraction layer between target encodings and language-specific syntax printers.
- Risks:
  - The class retains mutable state like `m_need_escape` and buffered wide output; callers should use instances in a single linear print flow.
  - `MAX_WCHARS = 4` assumes `wchar_iterator` conversion granularity never exceeds that bound.
- Study notes: extension points are protected virtuals, so non-C-like languages could subclass this while reusing conversion/repeat logic.
