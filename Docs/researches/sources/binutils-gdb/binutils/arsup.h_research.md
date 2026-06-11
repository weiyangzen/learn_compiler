# Research: sources/binutils-gdb/binutils/arsup.h

Source group: `group-000154-aadc342d3636`
Grouped report: `Docs/researches/groups/group-000154-aadc342d3636_research.md`

## `sources/binutils-gdb/binutils/arsup.h`
- Purpose: small interface for MRI `ar` support.
- Important symbols/configuration: `struct list { char *name; struct list *next; }`, command prototypes (`ar_open`, `ar_save`, `ar_replace`, `ar_delete`, `ar_addlib`, `ar_addmod`, `ar_extract`, etc.), parser hooks `yylex`/`yyparse`, `extract_file`, and `interactive`.
- Dependencies: exposes `bfd *` in declarations, so consumers must include BFD headers before or around it.
- Integration role: shared contract between `ar.c`, `arsup.c`, and the generated MRI parser/lexer.
- Risks/study notes: header is intentionally thin and relies on external global state; consumers need to know that many functions operate on implicit `obfd`/interactive state rather than explicit handles.
