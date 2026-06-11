# Research: sources/bpf-next/kernel/trace/trace_recursion_record.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_recursion_record.c`
Purpose: records and exposes unique recursion incidents detected by ftrace, with a tracefs file for inspection and truncation-based clearing.

Important symbols/configuration: `recursed_functions[]`, `nr_records`, and `cached_function` implement a bounded, racy-but-safe cache; `ftrace_record_recursion()` appends new `(ip,parent_ip)` pairs with `cmpxchg`; `recursed_functions_fops` exposes `recursed_functions` via seq_file; `CONFIG_FTRACE_RECORD_RECURSION_SIZE` fixes storage capacity.

Dependencies/integration: uses tracefs creation (`trace_create_file()`), `trace_seq` symbol printing, and is exported with `EXPORT_SYMBOL_GPL(ftrace_record_recursion)` for ftrace core use.

Risks: deliberate races trade exactness for lockup avoidance. Clearing sets `nr_records = -1` as a temporary disabled state; comments acknowledge windows where entries may be lost or zeroed.

Study notes: good example of low-overhead diagnostic recording under recursion-sensitive conditions. Read the large race comment in `ftrace_record_recursion()` carefully.
