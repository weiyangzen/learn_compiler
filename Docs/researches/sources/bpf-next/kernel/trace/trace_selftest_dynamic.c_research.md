# Research: sources/bpf-next/kernel/trace/trace_selftest_dynamic.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_selftest_dynamic.c`
Purpose: provides two simple noinline, noclone functions used as stable instrumentation targets by selftests.

Important symbols/configuration: `DYN_FTRACE_TEST_NAME()` and `DYN_FTRACE_TEST_NAME2()` each just return 0 but are compiled so mcount/ftrace hooks can attach predictably.

Dependencies/integration: referenced throughout `trace_selftest.c` for dynamic ftrace, filter, recursion, regs, and graph-storage tests.

Risks: essentially none beyond depending on compiler attributes preserving callsites.

Study notes: this file exists solely to keep selftest targets simple and discoverable.
