# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sk_storage_omem_uncharge.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sk_storage_omem_uncharge.c`
Purpose: verify socket local-storage cleanup and `sk_omem_alloc` state during destruction. `inet6_sock_destruct` locates a tracked socket by cookie and sentinel storage value `0xdeadbeef`, saving `sk_ptr`; `fexit/bpf_sk_storage_free` then confirms the same socket and records `omem`. Integration role is destructor-path observation for storage memory uncharge.
