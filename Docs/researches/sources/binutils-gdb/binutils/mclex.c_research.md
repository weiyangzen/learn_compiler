# Research: sources/binutils-gdb/binutils/mclex.c

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/mclex.c`
- Purpose: lexer for Windows message compiler (`mc`) source files, producing parser tokens and maintaining keyword tables for message metadata.
- Important symbols/config: exported lexer state flags `mclex_want_nl`, `mclex_want_line`, `mclex_want_filename`; input setup via `mc_set_content`/`mc_set_inputfile`; tokenization via `yylex`; keyword registry rooted at `keyword_top`.
- Dependencies: `windmc.h`, `mcparse.h`, Unicode helpers (`unichar_*`, `unicode_from_codepage`), `wind_find_language_by_id`, `yylval`, `fatal`, `xexit`, `safe-ctype`, and libc I/O/string APIs.
- Integration role: front end for the Windows `.mc` parser, handling comments, identifiers, numeric literals with base prefixes, line/file-name special modes, and predefined groups like severity/facility/language.
- Risks: global mutable lexer state makes reentrancy impossible; `mc_set_inputfile` leaks duplicated basename strings; numeric parsing does not validate digits against chosen base, it just accumulates any hex-like character sequence.
- Study notes: keyword list is maintained sorted by length then lexical bytes for lookup/update; duplicate handling is group-sensitive, allowing some group updates while rejecting true duplicate keywords.
