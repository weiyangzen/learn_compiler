# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_registry.cpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_test_registry.cpp`
Purpose: implements invoker creation and automatic global registration. Important symbols: `ITestInvoker` default hooks, `extractClassName`, `TestInvokerAsFunction`, `makeTestInvoker`, `AutoReg::AutoReg`. Dependencies: registry hub, string helpers, test case info factory. Integration: this is the runtime endpoint used by macro-generated `AutoReg` objects to register test cases during static initialization. Risks/study notes: `extractClassName` parses stringified method names heuristically; `AutoReg` swallows construction-time exceptions into startup-exception registry state.
