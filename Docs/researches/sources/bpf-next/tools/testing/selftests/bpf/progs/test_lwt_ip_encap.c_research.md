# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_ip_encap.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_ip_encap.c`
Two lightweight tunnel encapsulation programs that prepend GRE over IPv4 or IPv6. Important symbols are the local `grehdr`, the stack-built encapsulation headers, and `bpf_lwt_push_encap()` returning `BPF_LWT_REROUTE`. It integrates as lwt encap helper coverage; the risk/study point is the explicit endian-dependent IPv4 literals.
