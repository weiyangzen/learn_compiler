# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_noinline.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_noinline.c`
- Purpose: validates a noinline XDP load-balancer sample across IPv4/IPv6 and checks per-CPU stats aggregation.
- Important symbols/config: seeds `vip_map`, `ch_rings`, and `reals`, runs `balancer_ingress_v4` and `_v6`, checks returned magic value in the rewritten packet, then sums per-CPU `stats` entries and compares against `MAGIC_BYTES * NUM_ITER * 2`.
- Dependencies/integration: depends on `test_xdp_noinline.skel.h`, packet fixtures, and constants like `VIP_NUM`, `MAGIC_VAL`, `NUM_ITER` from included test headers.
- Risks/study notes: good example of data-path plus map-state verification; per-CPU stats aggregation is the main integration check beyond packet rewrite.
