# Research: sources/bpftrace/tests/type_system.cpp

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/bpftrace/tests/type_system.cpp`
Purpose: smoke/change-detector test for the type-system pass that builds `ast::TypeMetadata` from mock bitcode/modules. The single `basic` test runs `CreateTypeSystemPass()`, stringifies every discovered global/type/function entry, and checks membership in a large expected set.

Dependencies: `ast::PassManager`, `ast::BitcodeModules`, `CreateTypeSystemPass()`, and `get_mock_function_info()`. Integration role: guards the ABI-visible type inventory emitted by the type system, including structs, arrays, pointers, function signatures, iterator helpers, and a data marker symbol.

Risks/study notes: this is intentionally broad and brittle; any mock DWARF/IR evolution can break it. Because duplicate printable names are skipped via `removed`, it detects membership but not multiplicity or ordering.
