# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_parse_tcp_hdr_opt_dynptr.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_parse_tcp_hdr_opt_dynptr.c`
Dynptr rewrite of the previous TCP-option parser. Key differences are `bpf_dynptr_from_xdp()`, `bpf_dynptr_slice()`, and passing offset/remaining-byte state by pointer into `parse_hdr_opt()`. It serves as a side-by-side dynptr parsing example against the classic direct-access version.
