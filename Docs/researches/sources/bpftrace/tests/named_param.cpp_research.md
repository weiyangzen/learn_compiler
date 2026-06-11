# Research: sources/bpftrace/tests/named_param.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/named_param.cpp`
- Purpose: tests the AST pass that rewrites `getopt(...)`-style named parameter access into internal map access and validates option declarations.
- Important symbols: `ast::CreateNamedParamsPass()`, AST matchers asserting `getopt("hello")` becomes `MapAccess(Map("hello"), Integer(0))`, and consistency checks for default values and descriptions.
- Dependencies: `named_param.h`, `ast_matchers.h`, `parser.h`, `mocks.h`, `gtest/gmock`.
- Integration role: bridges source-level named option syntax into the internal representation consumed later by semantic/runtime layers.
- Risks/study notes: only literal defaults are allowed for the second argument; tests enforce that one option name cannot be declared with conflicting default values or descriptions across use sites.
