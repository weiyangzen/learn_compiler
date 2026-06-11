# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/parse_tcp_hdr_opt.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/parse_tcp_hdr_opt.c`
- Purpose: validates parsing of custom TCP header options from an IPv6 packet, in both classic-pointer and dynptr implementations.
- Important symbols/config: static packed `pkt` contains 16 bytes of TCP options with a placeholder option kind overwritten from skeleton rodata (`tcp_hdr_opt_kind_tpr`); both tests run XDP program `xdp_ingress_v6` and assert `server_id == 0xBBBBBBBB`.
- Dependencies/integration: uses `test_parse_tcp_hdr_opt*.skel.h`, shared packet/header definitions from `test_tcp_hdr_options.h`, and `bpf_prog_test_run_opts()`.
- Risks/study notes: packet fixture is crafted very specifically; valuable side-by-side comparison point for pointer-based versus dynptr-based parsing.
