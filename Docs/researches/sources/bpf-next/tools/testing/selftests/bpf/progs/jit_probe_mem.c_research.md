# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/jit_probe_mem.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/jit_probe_mem.c`
Purpose: exercises JITed memory access on a kptr acquired from a test kfunc and stored in a global map-like slot `v`. It reads fields from `struct prog_test_ref_kfunc` via inline asm and accumulates them into `total_sum`, with `bpf_kptr_xchg` used to install/release ownership. Risk focus is direct access through `PTR_UNTRUSTED`-style memory and correct release on failure paths.
