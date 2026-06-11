# Research: sources/bcc/examples/tracing/hello_fields.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/hello_fields.py`
- Purpose: “Hello World” kprobe example using `trace_fields()` formatting.
- Key symbols/config: inline BPF function writes `Hello, World!` to trace pipe; Python attaches to syscall `clone`.
- Integration/risk/study notes: simplest trace-pipe consumer pattern.
