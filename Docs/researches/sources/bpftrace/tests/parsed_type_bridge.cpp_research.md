# Research: sources/bpftrace/tests/parsed_type_bridge.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/parsed_type_bridge.cpp`
- Purpose: tests bidirectional conversion between parser-level `ast::ParsedType` and semantic/runtime `SizedType`.
- Important symbols: `parsed_type_to_sized_type()`, `sized_type_to_parsed_type()`, and coverage for builtin scalars, `string[N]`, arrays, pointers, named structs/unions/enums, typedef-like identifiers, and nested pointer/array compositions.
- Dependencies: `parsed_type_bridge.h`, AST infrastructure, `ast_matchers.h`, `gtest/gmock`.
- Integration role: defines the translation layer between syntax trees and the internal type system used by later passes.
- Risks/study notes: string arrays normalize to `CreateString(size)` rather than generic array-of-char semantics; typedef-like identifiers and named C types are preserved by name, so naming fidelity matters.
