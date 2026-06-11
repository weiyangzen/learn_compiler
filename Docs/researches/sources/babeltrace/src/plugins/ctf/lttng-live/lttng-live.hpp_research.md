# Research: sources/babeltrace/src/plugins/ctf/lttng-live/lttng-live.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/lttng-live.hpp`
- Purpose: declares the live source component’s data model, statuses, and public entry points.
- Important symbols: `lttng_live_stream_state`, `lttng_live_stream_iterator`, `lttng_live_metadata`, `lttng_live_trace`, `lttng_live_session`, `lttng_live_component`, `lttng_live_msg_iter`, `lttng_live_iterator_status`, and all major lifecycle/network helper declarations.
- Dependencies/config: connects live viewer protocol pieces (`lttng-viewer-abi.hpp`, `viewer-connection.hpp`) with shared metadata parsing and message iterator types.
- Integration role: provides the ownership graph for live mode: component owns iterator capability, iterator owns sessions, sessions own traces, traces own metadata and stream iterators.
- Risks: many cross-links are weak pointers/references; `active_stream_iter` is manually maintained and asserted on teardown; metadata parser creation is deferred until the first section arrives, so callers must handle absent `traceCls()` until then.
- Study notes: the `format_as()` helpers for stream and iterator states are useful for log readability and indicate this code relies heavily on debug logging to reason about state transitions.
