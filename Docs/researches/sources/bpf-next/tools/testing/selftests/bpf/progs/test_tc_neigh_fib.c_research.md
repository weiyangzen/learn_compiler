# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_neigh_fib.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_neigh_fib.c`
- Purpose/integration: similar redirect test, but route/neighbor resolution is derived from `bpf_fib_lookup()` instead of hardcoded endpoint checks.
- Key symbols/deps/risks: `fill_fib_params_v4/v6`, `tc_redir()`, and `bpf_redir_neigh` fallback when `BPF_FIB_LKUP_RET_NO_NEIGH`. Success path manually writes resolved MACs before `bpf_redirect()`. Limited parsing: only basic IPv4/IPv6 headers are considered.
