# Research: sources/bcc/libbpf-tools/solisten.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/solisten.c`
CLI/loader for listen tracing. It ensures CO-RE BTF, applies PID filtering via rodata, prefers `fexit` when `fentry_can_attach("inet_listen", NULL)` succeeds, and prints perf events with optional timestamps. Important dependencies are `btf_helpers.h` for `ensure_core_btf()` and `trace_helpers.h` for timestamp formatting; study the attach-mode switch because it disables either the kprobe pair or the single `fexit` program.
