# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_registry.hpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_registry.hpp`
Purpose: public/internal registration helpers and macros for plain tests, method tests, persistent fixtures, and direct function registration. Important symbols: `TestInvokerAsMethod`, `TestInvokerFixture`, `NameAndTags`, `AutoReg`, `INTERNAL_CATCH_TESTCASE*`, `*_METHOD*`, `*_PERSISTENT_FIXTURE*`, `INTERNAL_CATCH_REGISTER_TESTCASE`. Dependencies: test invoker interface, unique-name/preprocessor helpers. Integration: primary macro substrate for non-template test registration. Risks/study notes: alternate path for `CATCH_CONFIG_EXPERIMENTAL_STATIC_ANALYSIS_SUPPORT` replaces real registration with dummy use to keep code analyzable.
