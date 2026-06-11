# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/ife.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/ife.json`
Purpose: extensive schema for `ife` encode/decode action parsing, metadata selection, controls, bounds checking, lifecycle, and JSON verification after replacement. Important symbols/config: covers encode metadata sources (`mark`, `prio`, `tcindex`), MAC src/dst, custom `type`, every control action, index and field bounds, invalid arguments, cookies, delete/replace, and decode-to-encode transformation checks via `matchJSON`. Dependencies/integration: namespace plugin, tc CLI/JSON output, and action flush/setup patterns. Risks/study notes: this is one of the richest parser suites in the subset; it includes duplicate semantic cases and several negative tests that clarify field width limits (32-bit marks/prios/indexes, 16-bit tcindex, 16-bit type).
