# Research: sources/bpftrace/tests/macro_expansion.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/macro_expansion.cpp`
- Purpose: tests AST macro expansion semantics after parse, including hygiene, overload selection, recursion detection, and diagnostics.
- Important symbols: helper `test()` runs `CreateParsePass()` then `ast::CreateMacroExpansionPass()`; cases cover macros over expressions, variables (`$x`), maps (`@x`), overloading by arg count and arg kind, and warning/error capture.
- Dependencies: `macro_expansion.h`, `parser.h`, `mocks.h`, mock `BPFtrace`, `gtest`.
- Integration role: validates the language-level macro system before type checking and later lowering.
- Risks/study notes: the pass intentionally runs without C macro or tracepoint expansion; error strings are detailed and location-rich, so they are brittle by design; tests enforce hygienic restrictions like “maps must be passed into the macro as arguments.”
