# Research: sources/binutils-gdb/gdb/unittests/lookup_name_info-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/lookup_name_info-selftests.c`
- Purpose: tests parameter stripping and language-specific lookup-name normalization in `lookup_name_info`.
- Important symbols: `check_make_paramless`, macros `CHECK`, `CHECK_INCOMPL`, `lookup_name_info lookup_name (...)`, `language_lookup_name`.
- Dependencies: `symtab.h`, language enums (`language_ada`, `language_go`, `language_fortran`, `language_d`, `language_cplus`), `symbol_name_match_type::FULL`.
- Integration role: ensures the name canonicalization layer feeding symbol lookup/completion behaves differently for exact lookup vs completion mode and respects per-language conventions.
- Risks/study notes: completion mode intentionally preserves incomplete C++ signatures where exact lookup returns empty; D is documented here as lacking parameter stripping support.
