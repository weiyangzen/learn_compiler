# Research: sources/elfutils/tests/line2addr.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/line2addr.c`
Purpose: reverse lookup from `file[:line]` to code addresses through Dwfl source mapping. Important symbols: `print_address` optionally relocates addresses back to section-relative form using `dwfl_module_relocations`/`dwfl_module_relocate_address`; `handle_module` calls `dwfl_module_getsrc_file` and prints matching line records; main parses `file:line` with `%m[^:]:%d`. Dependencies: `dwfl_standard_argp`, `dwfl_getdwarf`, `Dwfl_Line` APIs, `system.h`. Integration role: complements addr2line-style address-to-line tests with line-to-address coverage. Risks/study notes: line `0` is accepted when no explicit line is given, matching semantics depend on Dwfl internals, and malformed inputs are mostly just “ignored”.
