# Research: sources/bpf-next/samples/bpf/map_perf_test.bpf.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/map_perf_test.bpf.c`
A battery of BPF syscall hooks used purely to stress different map types and operations: preallocated hash/percpu hash, kmalloc/no-prealloc maps, LRU variants including array-of-inner-LRU maps, LPM trie lookup, and repeated lookup loops. Important symbols are the many map declarations, `BPF_KSYSCALL` handlers keyed to syscalls like `getuid`, `connect`, `gettid`, and the `connect`-based test-case multiplexing using crafted IPv6 destination fields. Integration role is kernel-side workload generation for the perf user harness. Risks are benchmark fidelity and verifier complexity; this is intentionally synthetic and depends on exact syscall hooks and test encodings.
