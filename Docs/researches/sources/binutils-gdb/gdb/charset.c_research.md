# Research: sources/binutils-gdb/gdb/charset.c

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/charset.c`
- Purpose: implements GDB-wide host/target charset management, conversion, charset discovery, and `wchar_iterator`.
- Important symbols/configuration:
  - Global settings and show/set handlers: `host_charset_name`, `target_charset_name`, `target_wide_charset_name`, `show_*`, `validate`.
  - `host_charset`, `target_charset`, `target_wide_charset`: runtime accessors with `"auto"` resolution.
  - `convert_between_encodings`: central iconv wrapper with obstack output and optional transliteration-to-escape behavior on invalid input.
  - `wchar_iterator`: incremental converter from target bytes to internal `gdb_wchar_t`.
  - Charset discovery: `find_charset_names`, with platform-specific branches using `iconvlist`, spawning `iconv -l`, or `PHONY_ICONV`.
  - `INIT_GDB_FILE (charset)`: module initialization registering `set/show charset`, `host-charset`, `target-charset`, `target-wide-charset`.
- Dependencies: CLI command framework, obstack support, environment/process helpers, arch utilities, optional Win32 APIs, and iconv.
- Integration role: foundational conversion service used by expression parsing, string/value printing, and any feature that moves text between host and inferior encodings.
- Risks:
  - Multiple platform/configuration branches (`PHONY_ICONV`, `iconvlist`, external `iconv -l`, Win32) mean behavior varies materially by build environment.
  - `convert_between_encodings` may emit octal escape text instead of converted bytes when `translit_char` is requested; callers must expect mixed semantic output.
  - Runtime charset auto-detection can depend on locale/`nl_langinfo` or codepage quirks; comments already document Solaris/Darwin/Windows edge cases.
- Study notes: the file is split into three big concerns: settings/commands, conversion primitives, and charset enumeration. `wchar_iterator` is especially important because `char-print.c` builds on it.
