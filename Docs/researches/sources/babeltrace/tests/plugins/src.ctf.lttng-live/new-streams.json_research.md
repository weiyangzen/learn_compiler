# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/new-streams.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/new-streams.json`
Purpose: config for testing late stream discovery during an inactivity window. Important configuration: one session with two traces, `first-trace` created at timestamp `0` and given beacons on `first_trace_stream_0`, and `second-trace` created later at `80`. Integration role: exercises `has_new_data_stream` signaling plus subsequent `get new stream infos` handling in the live source. Risk note: beacon map keys must match actual data stream filenames for the injected inactivity entries to land in the right index.
