# Research: sources/binutils-gdb/libiberty/d-demangle.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/d-demangle.c`
- Purpose: D language symbol demangler for libiberty; exported entry point is `dlang_demangle`.
- Important symbols/configuration: custom `string` builder helpers; `struct dlang_info` tracks source start and backref recursion guard; major parsers include `dlang_parse_mangle`, `dlang_parse_qualified`, `dlang_type`, `dlang_function_type`, `dlang_parse_template`, and `dlang_value`. `TEMPLATE_LENGTH_UNKNOWN` handles template names with unknown encoded length.
- Dependencies/integration: uses `safe-ctype.h`, `demangle.h`, and libiberty allocation macros (`XNEWVEC`, `XRESIZEVEC`, `XDELETEVEC`). It is a standalone recursive-descent parser for D mangling syntax, including back references, templates, tuples, literals, calling conventions, and compiler-generated magic names.
- Risks/study notes: heavy recursion and pointer arithmetic make malformed-input handling critical; many helpers return `NULL` on parse failure and rely on callers to stop cleanly. Back-reference handling uses `last_backref` to avoid recursive loops. Worth studying the reordering in `dlang_function_type` and the distinction between identifier backrefs vs type backrefs.
