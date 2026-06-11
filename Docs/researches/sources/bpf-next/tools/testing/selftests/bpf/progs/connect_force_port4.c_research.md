# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/connect_force_port4.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/connect_force_port4.c`
Purpose: service-translation test that forces local bind and rewrites peer-visible IPv4 addresses/ports across connect/getsockname/getpeername hooks. Key symbols are global `port`, `service_mapping` (`BPF_MAP_TYPE_SK_STORAGE`), `struct svc_addr`, and the three hooks `connect4()`, `getsockname4()`, `getpeername4()`; dependencies include `bpf_sk_storage_get()` and helper `get_set_sk_priority()` from `bpf_sockopt_helpers.h`, with risks around storage lifetime, state coherence between hooks, and only rewriting when the configured backend port matches.
