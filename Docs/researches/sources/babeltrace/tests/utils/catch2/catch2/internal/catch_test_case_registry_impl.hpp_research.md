# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_case_registry_impl.hpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_case_registry_impl.hpp`
Purpose: declarations for registry helpers and `TestRegistry`. Important symbols: free functions `sortTests`, `filterTests`, `getAllTestCasesSorted`, class members holding owned infos/invokers and cached sorted handles. Dependencies: testcase/config interfaces, local `unique_ptr`. Integration: contract between registry hub and concrete test registry. Risks/study notes: `m_viewed_test_infos` is acknowledged as an interface workaround, so ownership/view duplication is intentional technical debt.
