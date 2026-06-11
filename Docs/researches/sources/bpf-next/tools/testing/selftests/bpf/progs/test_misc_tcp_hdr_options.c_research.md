# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_misc_tcp_hdr_options.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_misc_tcp_hdr_options.c`
Large sockops selftest for reserving, writing, parsing, and reading TCP header options, plus interaction with `TCP_SAVE_SYN`, `TCP_BPF_SYN`, and `TCP_NODELAY`. Important symbols are helper routines like `__check_active_hdr_in()`, `active_opt_len()`, `write_active_opt()`, and the state counters/flags for SYN/data/ACK/FIN/hwtstamp handling. It integrates as end-to-end header-option API coverage; study the strict return-code checks and distinction between active and passive sides.
