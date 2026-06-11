# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xsk.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xsk.c`
- Purpose: harness for AF_XDP tests over a veth pair, parameterized by SKB or DRV mode and individual test specs from `test_xsk.h`.
- Important symbols/config: `setup_veth()` creates multi-queue veths and optionally enables busy-poll-related sysfs knobs; `configure_ifobj()` fills ifindices/shared-UMEM flags; `test_xsk()` derives hardware ring sizes, cacheline-aware UMEM tailroom, initializes TX/RX `ifobject`s, generates default packet streams, and dispatches `test_func`.
- Dependencies/integration: built around helper types/functions from `test_xsk.h`, `network_helpers.h`, and `xsk_xdp_progs.skel.h`.
- Risks/study notes: this file is framework glue, not a single test case. The notable configuration detail is computing `umem_tailroom` from `MAX_SKB_FRAGS_PATH` and cache line size to match kernel skb shared-info layout.
