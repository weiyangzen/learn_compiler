# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_loop.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_loop.c`
- Purpose/integration: loop-pragma variant of the XDP tunnel sample, mainly to stress verifier support for `__pragma_loop_no_unroll` checksum accumulation.
- Key symbols/deps/risks: logic mirrors `test_xdp.c`, but the IPv4 checksum loop in `handle_ipv4()` is explicitly not unrolled. Otherwise dependencies and configuration are the same (`rxcnt`, `vip2tnl`).
