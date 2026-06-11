# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/rate-limited.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/rate-limited.json`
Purpose: minimal session config for a trace used with server-side packet-data response throttling. Important configuration: single `trace-with-index` session/trace, no extra beacons or metadata sections. Integration role: paired with `max_query_data_response_size` in tests to verify the client handles partial packet reads. Study note: the JSON itself is plain; the interesting behavior is activated by server constructor arguments.
