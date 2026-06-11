# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sk_bypass_prot_mem.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sk_bypass_prot_mem.c`
Purpose: test socket option `SK_BPF_BYPASS_PROT_MEM` and observe protocol memory accounting on socket initialization. It declares per-protocol ksyms for per-cpu forward allocation, sums them in `get_memory_allocated()`, captures allocations in `fentry_tcp_init_sock`/`fentry_udp_init_sock`, and verifies set/get sockopt in `cgroup/sock_create`, returning errors via `bpf_set_retval()`. Study note: the accounting path relies on specific `sk_prot` internals.
