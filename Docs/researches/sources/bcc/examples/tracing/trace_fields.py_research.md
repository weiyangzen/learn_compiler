# Research: sources/bcc/examples/tracing/trace_fields.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/trace_fields.py`
Purpose: smallest example of emitting a trace line from a kprobe and formatting selected `trace_fields()` columns. It attaches to the `clone` syscall and prints `"Hello, World!"`.

Important symbols/configuration: eBPF program `hello()` only calls `bpf_trace_printk`; user space uses `trace_print(fmt="{1} {5}")` to select PID and message fields. `b.get_syscall_fnname("clone")` abstracts syscall symbol naming.

Dependencies/integration/risk/study notes: integration is entirely through the kernel trace pipe, so this is suited for demonstration only. The hardcoded format string is useful for learning `trace_print` field indexes.
