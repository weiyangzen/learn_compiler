# Research: sources/bcc/examples/tracing/lbr.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/lbr.py`
- Purpose: advanced example using `bpf_get_branch_snapshot()` and a custom perf event to dump last-branch-record data when a syscall exit tracepoint or kretprobe fires.
- Key symbols/config: `branch_entry` percpu array buffer, generated conditions for return-value and PID filtering, perf branch sampling attr (`KERNEL|USER|COND`), and Python-side parser/pretty-printer with optional `addr2line`.
- Integration/risk/study notes: strong study value for dynamic BPF-text generation plus perf setup; output parsing depends on exact `bpf_trace_printk` tags, and `addr2line` resolution is optional but external.
