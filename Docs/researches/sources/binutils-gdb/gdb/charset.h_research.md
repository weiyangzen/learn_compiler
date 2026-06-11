# Research: sources/binutils-gdb/gdb/charset.h

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/charset.h`
- Purpose: public interface for charset conversion and wide-character iteration.
- Important symbols:
  - accessors: `host_charset`, `target_charset`, `target_wide_charset`.
  - `transliterations` enum and `convert_between_encodings`.
  - `wchar_iterate_result` and `wchar_iterator` class.
  - `host_letter_to_control_character`, `HOST_ESCAPE_CHAR`, `HOST_UTF32`.
- Dependencies: vector support and externally provided `gdbarch`, `gdb_byte`, `iconv_t`, `gdb_wchar_t` types.
- Integration role: shared contract used by printers, parsers, and any module that needs encoding translation.
- Risks:
  - API exposes conversion in terms of raw bytes plus per-character width; callers must supply correct width semantics for variable-width encodings.
  - `wchar_iterator` documents that invalid input advances by constructor `WIDTH`, which is a policy choice callers must understand.
- Study notes: read the comments closely; they define the semantic contract more precisely than the types alone.
