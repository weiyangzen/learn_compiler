# Research: sources/bpf-next/samples/bpf/syscall_tp_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/syscall_tp_kern.c`
Tracepoint BPF object for syscall open/openat/openat2 entry and exit events, counting hits in single-element array maps `enter_open_map` and `exit_open_map`. Important details are the manually mirrored tracepoint argument structs and the `#if !defined(__aarch64__)` exclusions for old `open` hooks. Integration role is a minimal correctness test for tracepoint attachment. Risk is ABI coupling to tracepoint payloads and architecture-conditional coverage.
