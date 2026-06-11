# Research: sources/bcc/tools/mdflush.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/mdflush.py`
- Purpose: traces MD RAID flush requests and prints PID/command/device for each event.
- Important symbols/config: a single kprobe `kprobe__md_flush_request` reads the current comm and resolves disk name from `struct bio`; compile-time field selection handles `bio->bi_bdev` vs `bio->bi_disk`.
- Dependencies/integration: uses `BPF.kernel_struct_has_field('bio', 'bi_bdev')` to patch the correct member access before compilation.
- Risks/study notes: comments note kernel-structure churn; this is event-only tracing with no latency or size accounting.
