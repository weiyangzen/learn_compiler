# Research: sources/bpf-next/samples/seccomp/bpf-helper.h

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/seccomp/bpf-helper.h`
- Purpose / key symbols: macro DSL for classic-BPF seccomp filters, including label placeholders, width/endian-aware syscall-argument loaders, and 32/64-bit comparison macros like `JEQ`, `JLT`, `ARG`, and `LOAD_SYSCALL_NR`.
- Dependencies / integration / risks / study notes: depends on `seccomp_data`, endianness macros, and word-size detection; integration role is ABI-sensitive because it abstracts the exact offsets and split-hi/lo handling for 64-bit arguments; study note is that the 64-bit comparison macros assume `ARG_64` has populated `M[0]`/`M[1]`, so macro ordering matters.
