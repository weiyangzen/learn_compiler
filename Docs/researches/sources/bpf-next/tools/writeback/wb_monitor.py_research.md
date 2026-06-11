# Research: sources/bpf-next/tools/writeback/wb_monitor.py

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/writeback/wb_monitor.py`
`drgn` monitor for writeback stats per backing device, optionally broken down by cgroup writeback instances. Important symbols are `WbStats`, `BdiStats`, page-to-kB conversion via `K()`, and the `-c` mode that prints per-`bdi_writeback` entries before aggregated BDI totals. Similar to `wq_monitor.py`, “json” mode prints Python dicts, not JSON text.
