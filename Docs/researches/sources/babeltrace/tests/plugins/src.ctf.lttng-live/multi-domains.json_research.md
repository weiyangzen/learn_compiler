# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains.json`
Purpose: baseline multi-domain config for dataset `1/...`, advertising `kernel` then `ust`. Important configuration: same-name/same-host dual-session setup, minimal fields only. Integration role: drives attach/list/compare tests that expect the consumer to merge domains into one logical session. Risk note: same-name multi-session configs are intentionally ambiguous server-side, so client-side grouping logic is what gets exercised.
