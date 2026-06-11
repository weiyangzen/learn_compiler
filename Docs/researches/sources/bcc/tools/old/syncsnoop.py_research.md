# Research: sources/bcc/tools/old/syncsnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/syncsnoop.py`
Purpose: smallest possible example tracing `sync()` syscall entry. Important symbols: inline `kprobe__sys_sync` calling `bpf_trace_printk("sync()")`. Dependencies/integration: pure sample script using default trace pipe formatting. Risks/study notes: syscall symbol is legacy; no filtering or error handling; value is mostly pedagogical.
