# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_uncaught_exceptions.cpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_uncaught_exceptions.cpp`
Purpose: abstraction over checking active exception unwinding. Important symbols: `uncaught_exceptions()`. Dependencies: config headers, `<exception>`. Integration: other internals can ask one function regardless of C++ version or exception-disabled mode. Risks/study notes: returns `false` when exceptions are disabled, which is semantically different from the runtime state on exception-less builds.
