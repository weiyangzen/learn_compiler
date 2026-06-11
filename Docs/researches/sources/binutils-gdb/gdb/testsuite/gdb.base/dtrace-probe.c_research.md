# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dtrace-probe.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dtrace-probe.c`
Purpose: exercises statically defined tracing probe macros for probe discovery and enable-state tests. Key symbols/config: `TEST_TWO_LOCATIONS`, `TEST_PROGRESS_COUNTER_ENABLED`, `TEST_PROGRESS_COUNTER(name, i)`, loop and final breakpoint. Dependencies/integration: depends on generated/target-specific definitions in `dtrace-probe.h`. Risks/study notes: semantics come from probe macros unavailable here, so only the call sites are visible.
