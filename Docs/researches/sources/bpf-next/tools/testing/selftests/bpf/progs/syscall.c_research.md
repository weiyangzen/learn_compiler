# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/syscall.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/syscall.c`
Selftest for syscall helpers that issue `bpf_sys_bpf()` and `bpf_sys_close()` from BPF. `load_prog()` synthesizes BTF, creates a map, updates it, and loads a tiny XDP program; `update_outer_map()` manipulates an array-of-maps via FD lookup stored in `bpf_attr_array`; risks/study points are raw `union bpf_attr` construction, BTF encoding macros, and dependence on helper support for syscall-from-BPF.
