# Research: sources/elfutils/libcpu/i386_gendis.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libcpu/i386_gendis.c`
Purpose: build-time generator front-end that parses x86 instruction definition files and emits generated decode tables. Important symbols: `main`, globals `i386_in`, `outfile`, `infname`, parser entry `i386_parse`. Dependencies: generated lexer/parser (`i386_lex.l`, `i386_parse.y`), `system.h` for `error`, and fallback `error_message_count`. Integration role: maintainer-mode tooling that produces `i386_dis.h`/related generated assets consumed at runtime. Risks/study notes: it exits successfully only if the parser emitted no `error()` diagnostics; runtime libraries do not depend on it directly once generated headers exist.
