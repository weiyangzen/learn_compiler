# Research: sources/binutils-gdb/ld/ldlex.h

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/ldlex.h`
- Purpose: public lexer/parser interface header for linker command files and command-line parsing support.
- Important symbols: very large `enum option_values` assigns stable numeric IDs for long options without short forms; `input_type` selects lexer/parser mode (`input_script`, `input_mri_script`, `input_version_script`, `input_dynamic_list`, `input_defsym`, etc.); exports `parser_input`, `lineno`, `lex_string`.
- Dependencies: `<stdio.h>` plus generated lexer/parser code (`ldlex.l`, `lexsup.c`, `ldgram`).
- Integration role: `lexsup.c` uses the option enum for `getopt`; `ldmain.c`/parsers switch lexer modes before calling `yyparse`; diagnostics in `ldmisc.c` use `lineno`/`ldlex_filename()`.
- Risks/study notes: the option enum is effectively ABI between option table, parser, emulation backends, and generated sources. Many values are conditionally compiled or reserved for target emulation templates, so reordering is dangerous.
