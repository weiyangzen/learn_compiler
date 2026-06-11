# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_stack_raw_tp.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_stack_raw_tp.c`
Purpose: validates raw-tracepoint stack capture and perf-buffer delivery for kernel/user stacks and build IDs. Important pieces are `struct get_stack_trace_t`, `get_stack_print_output()`, symbol validation against `___bpf_prog_run`, and loading of both a valid and intentionally bad raw-tracepoint object. Dependencies: raw tracepoints, perf buffer API, kallsyms, CPU affinity, and external BPF object files. Risks/study notes: stack validation is weaker under JIT (`env.jit_enabled`), and the callback handles both truncated/raw and full structured payload formats.
