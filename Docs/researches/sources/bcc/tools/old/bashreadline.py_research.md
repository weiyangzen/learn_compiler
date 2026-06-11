# Research: sources/bcc/tools/old/bashreadline.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/bashreadline.py`
Purpose: legacy uretprobe example that prints commands returned by `/bin/bash` `readline()`. Important symbols: eBPF `printret()` reads `PT_REGS_RC(ctx)` into a fixed 80-byte buffer and emits via `bpf_trace_printk`; user space attaches `attach_uretprobe(name="/bin/bash", sym="readline")`. Dependencies/integration: depends on bash using `readline` in-process and on the older `trace_fields()` text channel. Risks/study notes: architecture/register assumptions are implicit, only captures up to 79 chars plus NUL, and `bpf_trace_printk` makes this more of a sample/legacy tool than production tracing.
