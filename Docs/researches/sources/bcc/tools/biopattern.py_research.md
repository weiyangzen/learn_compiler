# Research: sources/bcc/tools/biopattern.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/biopattern.py`
- Purpose: reports sequential vs random block I/O completion patterns per device.
- Important symbols/configuration: `counters` hash storing `last_sector`, `bytes`, `sequential`, `random`; `TRACEPOINT_PROBE(block, block_rq_complete)`; optional single-disk filter.
- Dependencies: `bcc.BPF`, `/proc/partitions`, `os.stat`.
- Integration role: lightweight tracepoint-based analytics tool; uses hash batch lookup/delete when available.
- Risks: “sequential” means `last_sector == current sector`, so it treats exact continuation only; missed events or merged requests distort ratios. One hash entry per device means concurrent streams on the same disk are conflated.
- Study notes: simple but good example of incremental state kept entirely in a hash map.
