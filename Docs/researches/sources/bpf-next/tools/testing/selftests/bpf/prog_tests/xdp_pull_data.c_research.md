# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_pull_data.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_pull_data.c`
- Purpose: validates `bpf_xdp_pull_data()` behavior for linear and multi-buffer packets under varied headroom/tailroom conditions.
- Important symbols/config: `find_xdp_sizes()` infers effective `xdp_frame` and `skb_shared_info` occupancy by running a helper program; `run_test()` synthesizes buffers with marker bytes around offset 1024 and computes special maximal pull lengths using `PULL_MAX`/`PULL_PLUS_ONE`.
- Dependencies/integration: relies on `test_xdp_pull_data.skel.h` exposing BSS fields `xdpf_sz`, `sinfo_sz`, `data_len`, and `pull_len`.
- Risks/study notes: strongly tied to kernel test-run XDP buffer layout; the test is careful to validate unchanged bytes around `data_end` after pulling and encode failure cases where no linear space remains.
