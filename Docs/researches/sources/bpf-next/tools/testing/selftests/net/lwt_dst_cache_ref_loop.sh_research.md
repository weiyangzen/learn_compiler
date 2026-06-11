# Research: sources/bpf-next/tools/testing/selftests/net/lwt_dst_cache_ref_loop.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lwt_dst_cache_ref_loop.sh`
Shell regression driver for lwtunnel dst-cache reference-loop bugs across ILA, IOAM6, RPL, and SEG6 encap routes. It uses `lib.sh` namespaces/setup helpers to build a three-namespace IPv6 forwarding topology, probes which encapsulation types are supported, then exercises input/output ping paths for each feature while relying on external kmemleak or crash observation rather than test output correctness. Dependencies are root, `ip`, relevant kernel modules/features, and namespace support; integration is as a selftest that always “passes” unless setup is impossible. Risks: explicitly documented potential kernel crash on unfixed kernels and intentionally weak oracle quality. Study note: this is a reproducer harness, not a strict assertion suite.
