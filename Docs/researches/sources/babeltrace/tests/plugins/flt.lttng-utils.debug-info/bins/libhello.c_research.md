# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/libhello.c

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/libhello.c`
- Purpose/key symbols: Tiny shared-library payload exposing `foo()`, `bar()`, and `baz()`, each emitting LTTng tracepoints and a `printf()`.
- Dependencies/integration: Includes `tp.h` with `TRACEPOINT_DEFINE`; the generated symbol/debug layout is what debug-info tests inspect for function name and source-line mapping.
- Risks/study notes: Source line placement matters because tests assert exact line numbers for `printf` and tracepoint call sites. Even small edits can invalidate address/line expectations.
