# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/tp.c

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/tp.c`
- Purpose/key symbols: Instantiates LTTng tracepoint probe code via `TRACEPOINT_CREATE_PROBES` and `tp.h`.
- Dependencies/integration: Required companion translation unit for the tracepoint provider declared in `tp.h`.
- Risks/study notes: Standard LTTng UST pattern; changes here affect generated probe objects and potentially debug symbol layout.
