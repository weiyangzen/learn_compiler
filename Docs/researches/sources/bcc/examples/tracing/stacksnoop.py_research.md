# Research: sources/bcc/examples/tracing/stacksnoop.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/stacksnoop.py`
Purpose: traces a named kernel function with a kprobe and prints the full kernel stack for each hit, optionally filtered by current PID and optionally showing symbol offsets. It is a stack-inspection demo, not an aggregator.

Important symbols/configuration: embedded C defines `BPF_STACK_TRACE(stack_traces, 128)` and submits `stack_id`, `pid`, `comm` through a perf buffer. The Python side injects a PID filter by string replacement, attaches to `args.function`, and resolves frames with `b.ksym(..., show_offset=offset)`.

Dependencies/integration/risk/study notes: integration depends on a resolvable kernel symbol and x86_64-oriented assumptions noted in the header. There is no guard for negative `stack_id`; if stack capture fails, `walk()` behavior depends on BCC/kernel handling.
