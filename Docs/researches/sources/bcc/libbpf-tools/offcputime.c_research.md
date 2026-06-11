# Research: sources/bcc/libbpf-tools/offcputime.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/offcputime.c`
- **Purpose:** CLI and summarizer for off-CPU stack aggregation, with PID/TID filtering and symbolized kernel/user stacks.
- **Important symbols/configuration:** Parses comma-separated PID/TID lists into fixed arrays, controls stack depth/storage sizes, block-time bounds, and optional task-state filtering. It configures BPF rodata and map sizes, selects `tp_btf` vs raw tracepoint, preloads filter maps, sleeps for the requested duration, then walks `info` and `stackmap` to print stacks and cumulative microseconds.
- **Dependencies/integration/risks:** Depends on `offcputime.skel.h`, `trace_helpers.h`, `ksyms`, and `syms_cache`. Integration role is post-processing only after capture completes. Risks include memory leaks from `strdup(arg)` in parsing, empty `sig_handler()` used only to interrupt sleep, no sort of output by hottest stack, and partial stack reporting when symbol caches fail.
