# Research: sources/bpftrace/tests/parser.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/parser.cpp`
- Purpose: very broad parser/frontend regression suite covering grammar, AST shape, diagnostics, printer round-tripping, attachpoint parsing, literals, types, control flow, config/import syntax, macros, records/tuples, and subprograms.
- Important symbols: helper `test_parse_failure()`, `test_macro_parse_failure()`, and templated `test()` that parses, runs `CreateParseAttachpointsPass()`, asserts AST matchers, then prints and reparses to keep parser/printer aligned.
- Dependencies: `parser.h`, AST/pass headers, `ast_matchers.h`, `mocks.h`, `printer.h`, `clang_parser.h`, `c_macro_expansion.h`, `gtest/gmock`.
- Integration role: functions as the main executable spec for the bpftrace language frontend, from raw source text to AST plus early attachpoint validation.
- Risks/study notes: this file is highly diagnostic-string-sensitive; round-trip tests couple parser and formatter behavior, which is useful but can obscure which side regressed; many tests depend on mock symbol/function info, so parser coverage includes some early semantic normalization.
