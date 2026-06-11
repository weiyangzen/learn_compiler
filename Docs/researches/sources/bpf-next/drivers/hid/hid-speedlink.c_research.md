# Research: sources/bpf-next/drivers/hid/hid-speedlink.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-speedlink.c`
- Purpose: fix a Speedlink mouse that exposes a keyboard LED interface and emits bad relative motion values causing cursor jumps.
- Key pieces: `speedlink_input_mapping()` drops `HID_UP_LED` usages, `speedlink_event()` filters X/Y relative events via `usage_table`, rejecting `abs(value) >= 256` and `value == 0`.
- Dependencies/integration: relies on `usage_table` to intercept only relative X/Y usages; otherwise generic HID handling remains in place.
- Risks/study notes: the filter is intentionally blunt and may discard large legitimate deltas if firmware behavior changes. This is a compact example of using `usage_table` to scope an `event` hook narrowly.
