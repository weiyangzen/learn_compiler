# Research: sources/bpf-next/kernel/trace/Kconfig

Source group: `group-003941-87a14728a8f9`
Grouped report: `Docs/researches/groups/group-003941-87a14728a8f9_research.md`

## `sources/bpf-next/kernel/trace/Kconfig`
- Purpose: Central Kconfig for tracing/ftrace infrastructure, tracer families, dynamic events, tracing selftests, and related benchmarking/debug options.
- Important configuration structure:
  - Capability booleans advertised by architectures: `HAVE_FUNCTION_TRACER`, `HAVE_DYNAMIC_FTRACE_*`, `HAVE_SYSCALL_TRACEPOINTS`, `HAVE_RETHOOK`, etc.
  - Core enablement chain: `TRACING`, `GENERIC_TRACER`, `TRACING_SUPPORT`, `menuconfig FTRACE`.
  - Major tracer features: `FUNCTION_TRACER`, `FUNCTION_GRAPH_TRACER`, `IRQSOFF_TRACER`, `PREEMPT_TRACER`, `SCHED_TRACER`, `HWLAT_TRACER`, `OSNOISE_TRACER`, `TIMERLAT_TRACER`, `MMIOTRACE`, `STACK_TRACER`.
  - Dynamic event stack: `KPROBE_EVENTS`, `UPROBE_EVENTS`, `EPROBE_EVENTS`, `FPROBE_EVENTS`, `SYNTH_EVENTS`, `USER_EVENTS`, `HIST_TRIGGERS`, `BPF_EVENTS`.
  - Build/tooling knobs: `BUILDTIME_MCOUNT_SORT`, `FTRACE_MCOUNT_USE_*`, selftests, recursion recording, GCOV, benchmark/test modules.
- Dependencies/configuration:
  - Many options are thin dependency routers selecting lower-level facilities like `RING_BUFFER`, `TRACEPOINTS`, `TASKS_RUDE_RCU`, `OBJTOOL`, `DEBUG_FS`, `PERF_EVENTS`, `BPF_SYSCALL`.
  - Choice blocks and defaults encode important policy, e.g. branch profiling defaulting to none, `DYNAMIC_FTRACE` defaulting `y` when supported.
- Integration role:
  - This file determines which tracing subsystems exist in the build and therefore which objects from `kernel/trace/Makefile` get linked.
  - Also encodes ABI-affecting or tooling-relevant choices, e.g. syscall buffer size, synthetic events, and remote tracing test support.
- Risks:
  - Dependency chains are dense; changing one symbol can silently enable substantial subsystems through `select`.
  - Several options explicitly add heavy runtime or boot-time overhead (`PROFILE_ALL_BRANCHES`, startup tests, ring buffer validation, hwlat/osnoise).
  - Some options are intentionally dangerous/debug-only (`KPROBE_EVENTS_ON_NOTRACE`, `MMIOTRACE_TEST`).
- Study notes:
  - Read `TRACING` vs `GENERIC_TRACER` carefully; the split is used to avoid circular dependencies and hide automatically selected internals.
  - The ftrace instrumentation pipeline is visible here: architecture capability -> `FUNCTION_TRACER` -> `DYNAMIC_FTRACE` -> recordmcount/objtool/patchable-entry selection.
