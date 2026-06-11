# Research: sources/bpf-next/kernel/trace/trace_stack.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_stack.c`
Purpose: stack tracer that records the maximum observed kernel stack depth and the call-chain layout responsible for it, with tracefs/sysctl controls and optional function filtering.

Important symbols/configuration: global `stack_dump_trace[]`, `stack_trace_index[]`, `stack_trace_max_size`, and `stack_trace_nr_entries`; `check_stack()` computes current depth and reconstructs per-frame sizes by scanning saved return addresses on the raw stack; `trace_ops` hooks ftrace via `stack_trace_call()`; tracefs files `stack_max_size`, `stack_trace`, and optionally `stack_trace_filter`; boot param `stacktrace[_filter=...]`; sysctl `kernel.stack_tracer_enabled`.

Dependencies/integration: uses stacktrace APIs, ftrace, tracefs, sysctl, and arch details like `THREAD_SIZE`, `MCOUNT_INSN_SIZE`, and optional `ARCH_FTRACE_SHIFT_STACK_TRACER`.

Risks: architecture-dependent heuristics are central. The frame-reconstruction algorithm assumes return addresses can be found on the current task stack and may shift indices for LR-saving architectures. It explicitly avoids NMI and non-task stacks. Recursive tracing is prevented via per-CPU `disable_stack_tracer`.

Study notes: the long comment before `check_stack()` is the real design doc. Read it to understand why `stack_trace_index[]` stores offsets, not sizes directly.
