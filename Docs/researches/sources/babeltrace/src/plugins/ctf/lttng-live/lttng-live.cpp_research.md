# Research: sources/babeltrace/src/plugins/ctf/lttng-live/lttng-live.cpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/lttng-live.cpp`
- Purpose: main implementation of the `src.ctf.lttng-live` source component. It manages viewer sessions/traces/streams, updates metadata and stream inventories, muxes messages across all live streams in timestamp order, and handles queries and component lifecycle.
- Important symbols: state helpers `lttng_live_stream_iterator_set_state()`, session/trace creation helpers, per-stream advancement pipeline `lttng_live_iterator_next_msg_on_stream()`, mux selection helpers `next_stream_iterator_for_trace/session()`, main iterator `lttng_live_msg_iter_next()`, component init/query/finalize entry points, and support/list-sessions queries.
- Dependencies/config: depends on viewer connection/session functions, metadata update functions, `ctf::src::MsgIter`, `muxing::MessageComparator`, and parameter validation for `inputs` plus `session-not-found-action`.
- Integration role: acts as an online scheduler around the generic CTF decoder. It maintains one `ctf::src::MsgIter` per live stream, then globally orders their next messages by timestamp before emitting them downstream.
- Risks: the state machine is subtle. Streams cycle through `ACTIVE_NO_DATA`, `ACTIVE_DATA`, `QUIESCENT`, `QUIESCENT_NO_DATA`, and `EOF`; correctness depends on repeated `CONTINUE` retries and on special handling for “late” discarded packets/events after inactivity beacons. The iterator also explicitly refuses reuse after interruption.
- Study notes: the most important invariant is monotonic downstream timestamps. When a live stream yields a message older than the last emitted message, only discarded-events/packets messages may be rewritten to preserve ordering; anything else is treated as an error.
