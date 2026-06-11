# Research: sources/bcc/tools/trace.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/trace.py`
Purpose: general-purpose tracing frontend that parses probe specifications and generates tailored BPF code for kprobes, kretprobes, tracepoints, uprobes, and USDT. Important symbols: `Probe` class (parser, expression rewriter, BPF generator, formatter, attacher), `Tool` class (CLI, program assembly, USDT enablement, main loop), alias maps for `argN`, `retval`, `$pid/$tgid/$uid/$task`, `StrcmpRewrite`, optional cgroup filter map, stack-trace maps, and aggregation via `symcount`. Dependencies/integration: deep BCC API surface (`BPF`, `USDT`, auto-includes, symbol resolution, stack maps, build-id stacks), dynamic codegen from user probe specs, and runtime attachment to kernel/user symbols or tracepoints. Risks/study notes: this file is effectively a mini DSL compiler, so correctness hinges on parsing/rewrite rules and kernel/userspace ABI assumptions; syscall indirect-arg handling, `@user` reads, USDT argument typing, self-filtering, and stack symbolization are the main areas to study first.
