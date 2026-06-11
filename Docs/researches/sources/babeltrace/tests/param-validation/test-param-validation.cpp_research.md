# Research: sources/babeltrace/tests/param-validation/test-param-validation.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/param-validation/test-param-validation.cpp`
- Purpose/key symbols: Table-driven tests for parameter validation descriptors. `runTest()` parses parameter strings, runs `bt_param_validation_validate()`, and checks either success or substring-matched error text.
- Dependencies/integration: Combines `bt_param_parse()` output with descriptor builders from `plugins/common/param-validation/param-validation.h`, including nested map/array/string-choice/custom validation cases.
- Risks/study notes: Good coverage of error-path formatting, especially nested parameter paths like `carottes[1].poireau`. Since assertions match substrings, the tests protect message content but allow surrounding formatting drift.
