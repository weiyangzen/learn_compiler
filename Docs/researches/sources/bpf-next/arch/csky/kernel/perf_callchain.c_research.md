# Research: sources/bpf-next/arch/csky/kernel/perf_callchain.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/perf_callchain.c`
Implements kernel and user callchain unwinding for perf sampling. Kernel unwinding walks frame-pointer-based `struct stackframe` and resolves ftrace graph returns; user unwinding reads frame tails from userspace and relies on code being compiled with `-mbacktrace`. Integration is perf callchain sampling; risk is incomplete or wrong user callchains when binaries/libc omit frame metadata or use `lr` as a temporary register.
