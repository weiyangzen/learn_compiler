# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_adjust_tail.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_adjust_tail.c`
- Purpose: broad coverage for XDP tail grow/shrink behavior on linear and fragmented packets, including architecture/page-size-specific limits.
- Important symbols/config: separate helpers test shrink, grow, maximal grow, fragmented shrink, and fragmented grow; page size gates 4K vs 64K scenarios; `test_xdp_adjust_tail_grow2()` inspects zero-filled grown regions and `ENOSPC` behavior from limited output copy size.
- Dependencies/integration: uses `test_xdp_adjust_tail_{shrink,grow}.bpf.o`, `pkt_v4`, `pkt_v6`, and raw buffers passed through `bpf_prog_test_run_opts()`.
- Risks/study notes: many assertions encode kernel memory-layout expectations (`XDP_PACKET_HEADROOM`, skb tailroom, page-size-dependent fragmentation), so this is a regression test for subtle XDP buffer management semantics.
