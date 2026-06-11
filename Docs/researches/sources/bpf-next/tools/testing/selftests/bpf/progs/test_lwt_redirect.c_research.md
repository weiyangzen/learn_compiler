# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_redirect.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_redirect.c`
LWT redirect test programs that optionally prepend a dummy MAC header then redirect to an interface derived from the destination IP’s low byte. Important helpers are `bpf_skb_change_head()`, `bpf_skb_store_bytes()`, and `bpf_redirect()` with or without `BPF_F_INGRESS`. It exists to validate redirect direction and MAC-handling behavior, not network correctness.
