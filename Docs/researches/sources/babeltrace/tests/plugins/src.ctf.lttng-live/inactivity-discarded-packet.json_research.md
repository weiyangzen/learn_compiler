# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/inactivity-discarded-packet.json

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/inactivity-discarded-packet.json`
- Purpose/key symbols: Mock live-session fixture for a trace with indexed packets and a `beacons` map specifying `"stream_0": [80]`.
- Dependencies/integration: Designed to emulate live behavior around inactivity/beacon handling for a specific packet-sequence scenario.
- Risks/study notes: The `beacons` payload is the interesting part; downstream tests likely interpret those numbers as inactivity positions or notification points.
