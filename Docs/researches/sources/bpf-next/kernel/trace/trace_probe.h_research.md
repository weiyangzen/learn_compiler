# Research: sources/bpf-next/kernel/trace/trace_probe.h

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_probe.h`
Purpose: public/common definitions for probe-based tracing: limits, fetch opcodes, type descriptors, probe argument/event structs, parse context, logging helpers, and exported APIs.

Important symbols/configuration: size and naming limits (`MAX_TRACE_ARGS`, `MAX_ARGSTR_LEN`, `MAX_PROBE_EVENT_SIZE`); `enum fetch_op` defines the mini bytecode stages from load/deref/store/modify/loop; `struct fetch_insn`, `struct fetch_type`, `struct probe_arg`, `struct trace_probe`, and `struct traceprobe_parse_context` are the central ABI between parser and runtime; parse-mode flags (`TPARG_FL_*`) distinguish kernel/user, entry/return, trace-event, fprobe, and tracepoint contexts.

Dependencies/integration: pulls in tracing core headers plus BTF, kprobes, perf, ptrace, tracefs. Macros like `DEFINE_FIELD` and `ASSIGN_FETCH_TYPE*` are used by probe implementations and by `trace_probe.c`.

Risks: the header duplicates `MAX_ARRAY_LEN` twice; consumers must respect flag constraints documented in comments because many helpers assume mutually exclusive combinations. `struct trace_probe` has a flexible-array layout, so allocation sites must size it correctly.

Study notes: this file is the best index for probe internals. The fetch-op staging in comments maps directly to the executor in `trace_probe_tmpl.h`.
