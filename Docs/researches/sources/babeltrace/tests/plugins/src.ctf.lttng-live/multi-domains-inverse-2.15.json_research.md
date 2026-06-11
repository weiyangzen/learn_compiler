# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-inverse-2.15.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-inverse-2.15.json`
Purpose: same logical multi-domain setup as `multi-domains-2.15.json`, but with `ust` listed before `kernel`. Important configuration: identical shared session name/host, distinct IDs, reversed trace path order. Integration role: intended to stress ordering stability when the relay advertises domains in the opposite order. Study note: useful when checking whether client ordering depends on announcement order instead of trace content/timestamps.
