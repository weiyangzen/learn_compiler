# Research: sources/bpf-next/samples/bpf/map_perf_test_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/map_perf_test_user.c`
Userspace benchmark driver that loads/attaches all perf-test BPF programs, optionally resizes maps before load, pre-populates maps for some tests, fills the LPM trie, forks one worker per CPU, pins each to an affinity, then measures event/lookup rates by issuing syscalls. Important symbols are `enum test_type`, `test_flags`, `fixup_map`, `pre_test_lru_hash_lookup`, and the per-test syscall loops. Dependencies are libbpf, CPU affinity, process forking, and detailed knowledge of the kernel-side syscall/test-case contracts. Risks are benchmark noise and complexity: results depend on CPU topology, scheduler behavior, map size choices, and the synthetic user-to-BPF signaling scheme.
