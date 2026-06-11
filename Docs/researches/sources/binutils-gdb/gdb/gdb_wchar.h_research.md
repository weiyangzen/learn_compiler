# Research: sources/binutils-gdb/gdb/gdb_wchar.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gdb_wchar.h`
- Purpose: portability layer for wide-character and iconv handling inside GDB.
- Important symbols/configuration: distinguishes full wchar+iconv systems, narrow-char fallback systems, and “phony iconv” systems. Defines `gdb_wchar_t`, `gdb_wint_t`, wrapper macros like `gdb_wcslen`, `gdb_iswprint`, `gdb_btowc`, `gdb_WEOF`, `LCST`, and the `INTERMEDIATE_ENCODING` selection logic. On Apple and ISO-10646 hosts it uses `intermediate_encoding()`.
- Dependencies: configure probes for iconv/wchar support, libc/libiconv behavior, host charset helpers, and an external `intermediate_encoding()` implementation when selected.
- Integration role: centralizes character-conversion policy so the rest of GDB can code against `gdb_*` abstractions instead of raw platform-specific wchar/iconv details.
- Risks: this is portability-critical and platform-quirk-heavy. Comments explicitly note broken or partial host implementations, including macOS Sonoma behavior. The fallback path may degrade non-ASCII output to escapes.
- Study notes: read this header before investigating encoding/display code; it defines the contract GDB uses for character-width portability.
