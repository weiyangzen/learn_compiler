# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/stored-values.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/stored-values.json`
Purpose: split-metadata config aimed at metadata evolution that requires more stored-value slots in the reader. Important configuration: one `stored-values` trace and a two-part `metadata-sections` sequence with an empty section inserted before line `37`. Integration role: used after generating a synthetic trace from `.mctf`, then attached through the faux relay. Study note: like `split-metadata.json`, behavior depends on metadata section boundaries rather than any special server flag.
