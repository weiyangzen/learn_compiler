# Research: sources/bpf-next/tools/testing/selftests/net/bpf.mk

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bpf.mk`
Shared BPF build rules for net selftests. It computes Clang system include forwarding for `--target=bpf`, builds `libbpf.a` into a scratch area, and compiles `*.bpf.c` into BPF objects with kernel/UAPI headers. Dependencies are Clang, libbpf source tree, and the kernel UAPI headers; binary-tooling relevance is high because include-path and target handling determine whether BPF samples compile reproducibly across architectures, including special `__riscv_xlen` defines.
