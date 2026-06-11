# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_case_registry_impl.cpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_case_registry_impl.cpp`
Purpose: runtime test registry operations: duplicate detection, sorting, filtering, sharding, and storage ownership. Important symbols: `enforceNoDuplicateTestCases`, `sortTests`, `isThrowSafe`, `filterTests`, `TestRegistry::registerTest/getAll*`. Dependencies: config interfaces, registry hub, sharding, `TestSpec`, `TestCaseInfoHasher`, `CATCH_ENFORCE`. Integration: central implementation behind Catch2’s test discovery/execution pipeline. Risks/study notes: sort cache only keys off `runOrder()`, not RNG seed, so correctness depends on config immutability per registry use; duplicate detection is deferred until first sorted access.
