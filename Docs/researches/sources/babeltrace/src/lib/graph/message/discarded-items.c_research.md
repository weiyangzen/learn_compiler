# Research: sources/babeltrace/src/lib/graph/message/discarded-items.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/message/discarded-items.c`
Implements discarded-events and discarded-packets messages, including creation with or without default clock snapshots, stream ownership, optional count property, and typed getters/setters for stream, count, clock snapshots, and default clock class. It depends on stream/stream-class capabilities, clock snapshots, generic message initialization, and property helpers; integration-wise these messages participate in normal iterator flows and are specially handled during auto-seek in `iterator.c`. Risks/study notes: creation strictly validates stream-class support and whether clock snapshots are required/forbidden, count remains “not available” unless explicitly set, and auto-seek can later adjust the beginning clock snapshot and intentionally clear count availability.
