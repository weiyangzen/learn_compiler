# Research: sources/bcc/tools/lib/ustat.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/lib/ustat.py`
- Purpose: periodically scans processes of selected high-level runtimes, attaches USDT probes, and reports per-process rates for methods, GC, object creation, class loads, exceptions, and threads.
- Important symbols/config: `Category` normalizes event families; each `Probe` discovers target PIDs by `/proc/*/comm`, enables configured USDT probes, generates one BPF counter map per event, and returns per-PID counts.
- Dependencies/integration: unlike one-shot per-process tools, this attaches globally to deduplicated uprobes with `pid=-1` after harvesting active probes from all USDT contexts; shell wrappers like `javastat.sh` and `nodestat.sh` front it.
- Risks/study notes: attach/detach occurs every interval, which is heavier but allows process discovery refresh; comments explain why raw `USDT` attach is avoided for duplicate uprobes; “newly-created processes only next interval” is an intentional design limit.
