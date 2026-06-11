# Research: sources/bpf-next/samples/ftrace/ftrace-direct-modify.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/ftrace-direct-modify.c`
- Purpose: demonstrates `modify_ftrace_direct()` by alternating a direct ftrace trampoline between two handlers on `schedule`.
- Key symbols: arch-specific assembly exports `my_tramp1`/`my_tramp2`; `simple_thread()` toggles `tramps[t]` every 2 seconds; `register_ftrace_direct()` plants the initial direct call.
- Dependencies/integration: depends heavily on per-arch calling convention details and ftrace direct-call API (`register_ftrace_direct`, `modify_ftrace_direct`, `unregister_ftrace_direct`).
- Risks/study notes: correctness is architecture-sensitive because trampolines must preserve exactly the registers/return target ftrace expects; `ftrace_set_filter_ip()` return value is ignored; kthread lifetime controls when trampoline swapping stops.
