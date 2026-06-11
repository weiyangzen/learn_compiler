# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_netfilter_link_attach.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_netfilter_link_attach.c`
Minimal netfilter-link attach selftest. The program takes `struct bpf_nf_ctx *` and always returns `NF_ACCEPT`. It exists to validate attachment/link plumbing for the `netfilter` program type.
