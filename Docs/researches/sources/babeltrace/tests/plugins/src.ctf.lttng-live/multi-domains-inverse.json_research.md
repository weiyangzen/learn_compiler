# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-inverse.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-inverse.json`
Purpose: v1-style multi-domain config using dataset `1/...`, again reversing `ust`/`kernel` order. Important configuration: duplicate session name `multi-domains`, IDs `0` and `1`, one trace per descriptor. Integration role: paired with comparison tests against `src.ctf.fs` to ensure live ordering matches filesystem parsing even when relay-side session order is inverted. Study note: trace format comes from on-disk metadata, not this file.
