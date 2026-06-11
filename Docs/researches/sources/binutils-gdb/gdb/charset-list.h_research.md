# Research: sources/binutils-gdb/gdb/charset-list.h

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/charset-list.h`
- Purpose: compile-time fallback/default list of supported charset names, used when runtime discovery is unavailable or insufficient.
- Important symbols/configuration:
  - `DEFAULT_CHARSET_NAMES` macro contains `"auto"` first, followed by a very large iconv-derived charset alias list.
  - Comment documents generation via `iconv -l | sed ...`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: feeds `default_charset_names` in `charset.c`; also defines expected ordering semantics (`"auto"` first).
- Risks:
  - This list is static and alias-heavy; it can drift from the platform’s actual iconv support or include duplicates/legacy names.
  - Because it is a macro, compile-time inclusion size is large and easy to overlook.
- Study notes: it is data, not logic; the key behavior is that `"auto"` must remain the first entry.
