# Research: sources/bcc/tools/biolatency.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/biolatency.py`
- Purpose: summarizes block I/O latency as a histogram, optionally per disk, per flags, with queued-time mode and extension stats.
- Important symbols/configuration: `start` hash keyed by `{dev, sector, [flags]}`; histogram `dist`; optional `extension` array storing total/count; dynamic selection of kprobes vs tracepoints and request field names (`rq_disk` vs `q->disk`).
- Dependencies: `bcc.BPF`, `argparse`, `/proc/diskstats`, block-layer probes/tracepoints.
- Integration role: classic BCC tool with adaptive kernel compatibility logic and multiple output formats including JSON.
- Risks: correlation by `{dev, sector}` can collide for reused sectors; start/done attachment choices vary by kernel and queued-mode flag. The tool disables `-F` when forced onto tracepoints because required flags are unavailable.
- Study notes: good reference for cross-kernel attach fallback strategy and dynamic BPF source patching.
