# Research: sources/bcc/examples/cpp/KFuncExample.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/KFuncExample.cc`
- Purpose: example using newer kfunc/kretfunc tracing support on `__x64_sys_openat`.
- Important symbols/deps: embedded `KFUNC_PROBE` and `KRETFUNC_PROBE` submit filename/fd events to a perf buffer; userspace loads tracing programs with `BPF_PROG_TYPE_TRACING` and attaches them using `bpf_attach_kfunc`.
- Integration/risk/study: hard-coded to x86_64 syscall symbol naming and requires kernel support for kfunc tracing; unlike classic kprobes, explicit `load_func`/attach flow exposes lower-level BPF API usage.
