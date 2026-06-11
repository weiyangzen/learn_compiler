# Research: sources/bpf-next/samples/bpf/test_lru_dist.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/test_lru_dist.c`
- Purpose: userspace stress/analysis tool comparing kernel LRU hash-map behavior against a “perfect LRU” model and measuring loss/miss characteristics under single- and multi-process access patterns.
- Key pieces: `pfect_lru` is a software LRU backed by a normal BPF hash map storing node pointers; `read_keys()` loads an access distribution from a file; `test_lru_loss0/1()`, `test_parallel_lru_loss()`, and `test_parallel_lru_dist()` exercise `BPF_MAP_TYPE_LRU_HASH` with and without `BPF_F_NO_COMMON_LRU`.
- Integration/risk/study notes: depends on libbpf map-creation APIs and heavy use of `assert()`, `fork()`, and CPU affinity; results are workload- and CPU-count-sensitive; it uses a normal userspace hash map to track node pointers, so this is a comparative benchmark harness rather than a correctness proof of kernel internals.
