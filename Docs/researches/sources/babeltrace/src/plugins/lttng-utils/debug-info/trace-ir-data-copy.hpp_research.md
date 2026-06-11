# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-data-copy.hpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-data-copy.hpp`
- Purpose: declares the Trace IR data-copy helpers and shares the common mapping status type from `trace-ir-mapping.hpp`.
- Important symbols/config: exported functions cover trace, stream, packet, event, and generic field copying.
- Dependencies/integration: used by mapping code and event-message handling in the filter.
- Risks/study notes: this is a narrow helper interface; most policy lives in the `.cpp` implementation.
