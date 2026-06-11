# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_parse_tcp_hdr_opt.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_parse_tcp_hdr_opt.c`
XDP parser for a custom experimental TCP option carrying `server_id`, using classic packet-pointer access. Important symbols are `tcp_hdr_opt_kind_tpr`, `tcp_hdr_opt_len_tpr`, `hdr_opt_state`, `parse_hdr_opt()`, and global `server_id`. It integrates as a realistic bounded TCP-option parser; study the conservative bounds checks and max-iteration limit of 15.
