# Research: sources/binutils-gdb/libiberty/safe-ctype.c

Source group: `group-000526-de8a07417ae4`
Grouped report: `Docs/researches/groups/group-000526-de8a07417ae4_research.md`

## `sources/binutils-gdb/libiberty/safe-ctype.c`
- Purpose: locale-independent `ctype` replacement tables backing `safe-ctype.h` macros with defined behavior for all `char` values and `EOF`.
- Important symbols/config: `_sch_istable`, `_sch_tolower`, `_sch_toupper`; mask macros (`L`, `XL`, `U`, `D`, `P`, etc.); compile-time requirement `EOF == -1`; `HOST_CHARSET` gates ASCII vs EBCDIC handling.
- Dependencies/integration: depends on `ansidecl.h`, `safe-ctype.h`, and `stdio.h`; this is foundational infrastructure for parsers/lexers elsewhere in libiberty, including Rust demangling.
- Risks/study notes: only ASCII tables are implemented; EBCDIC and unknown host charsets hard-fail at compile time; bytes 128-255 are deliberately classified as false in ASCII mode, which is safe but intentionally non-locale-aware.
