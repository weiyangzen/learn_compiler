# Research: sources/bpf-next/tools/perf/util/ordered-events.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/ordered-events.h`
- Purpose: declares the ordered-event queue data structures and control APIs.
- Important symbols: `struct ordered_event`, `enum oe_flush`, `ordered_events__deliver_t`, `struct ordered_events_buffer`, `struct ordered_events`, plus inline setters for allocation cap and copy-on-queue.
- Dependencies/integration: queue nodes store original `union perf_event *`, source file path, and file offset for downstream replay/reporting.
- Risks/study notes: consumers must initialize before use and explicitly free/reinit; `max_alloc_size` is a hard cap influencing allocation failure and forced flush behavior.
