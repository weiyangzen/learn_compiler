# Research: sources/bpf-next/scripts/genksyms/genksyms.h

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/genksyms/genksyms.h`
- Purpose: shared declarations for the `genksyms` parser and symbol engine.
- Important symbols: `enum symbol_type`, `enum symbol_status`, `struct string_list`, `struct symbol`, parser prototypes, and `YYSTYPE` definition as `struct string_list **`.
- Dependencies/integration: defines the memory-allocation helpers `xmalloc`/`xstrdup` used throughout the old toolchain. Also exposes `dont_want_type_specifier`, which the parser/lexer likely coordinate on.
- Risks/study notes: this header encodes parser data-structure layout, so yacc/flex output and `genksyms.c` are tightly coupled.
