# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_adjust_frags.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_adjust_frags.c`
- Purpose: validates an XDP program that mutates data spanning linear and fragmented packet regions during `bpf_prog_test_run`.
- Important symbols/config: hand-built buffers store an offset in the first word and marker bytes at target positions; repeated runs cover head-only, frag-only, head-to-frag, frag-to-frag, and oversized-buffer cases.
- Dependencies/integration: directly opens `test_xdp_update_frags.bpf.o`, grabs the first program, and uses `bpf_prog_test_run_opts()` without any live interface.
- Risks/study notes: assumptions about linear area size and `max_skb_frags` come from `/proc/sys/net/core/max_skb_frags` and kernel test-run implementation; last check intentionally expects `-ENOMEM` for unsupported synthetic frame sizes.
