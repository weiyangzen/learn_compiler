# Research: sources/babeltrace/tests/utils/catch2/catch2/catch_test_case_info.cpp

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/catch_test_case_info.cpp`
Purpose: implements test-case metadata parsing, especially tags and special properties. Important symbols: `parseSpecialTag`, `enforceNotReservedTag`, `TestCaseInfo` constructor, `addFilenameTag()`, `tagsAsString()`, and ordering/comparison helpers. Dependencies/integration: normalizes tags into backing storage, marks hidden/throws/benchmark/etc. properties, and feeds registry/filtering code. Risk note: tag parsing is strict and assertion-heavy; merged hidden tags like `[.foo]` are split semantically into hidden plus `foo`.
