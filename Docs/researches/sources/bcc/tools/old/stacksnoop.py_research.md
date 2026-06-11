# Research: sources/bcc/tools/old/stacksnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/stacksnoop.py`
Purpose: prints every kernel stack observed at one probed kernel function rather than aggregating counts. Important symbols: eBPF helper `print_frame()`, `trace_stack()`, blank-line separators, and optional verbose user formatting. Dependencies/integration: uses `bpf_trace_printk` for each frame, so output is event-by-event and higher overhead. Risks/study notes: frame walking is x86_64-specific and limited to 10 frames; suitable for debugging/proof-of-concept, not scaled tracing.
