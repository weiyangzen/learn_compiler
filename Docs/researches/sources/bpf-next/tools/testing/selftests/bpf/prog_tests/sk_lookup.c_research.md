# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_lookup.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_lookup.c`
- Purpose: end-to-end selftest for the `BPF_SK_LOOKUP` netns hook, covering attach/query semantics, socket redirection, lookup drops, helper behavior, reuseport interaction, and multi-program execution order.
- Important symbols/configuration: `struct test` parameterizes each scenario; `attach_lookup_prog()` binds programs to `/proc/self/ns/net`; `update_lookup_map()` populates the BPF socket map used by lookup programs; `switch_netns()` creates an isolated netns and configures loopback IPv6 addresses.
- Dependencies: heavy use of `network_helpers.h`, `test_progs.h`, libbpf APIs, `test_sk_lookup.skel.h`, and socket options like `SO_ATTACH_REUSEPORT_EBPF`, `SO_COOKIE`, `IP[V6]_RECVORIGDSTADDR`.
- Integration role: this is the userspace harness for a generated BPF skeleton, validating kernel lookup-path behavior with real TCP/UDP sockets and with `bpf_prog_test_run_opts()` for direct helper/context tests.
- Risks: behavior is highly timing/state dependent; correctness assumes helper routines preserve expected socket state, reuseport selection ordering, and IPv4-mapped IPv6 handling; failures can come from kernel networking or namespace setup rather than BPF logic alone.
- Study notes: the file splits nicely into attach/query tests, live redirect/drop tests, helper-specific `sk_assign` tests, and ordered multi-program tests; `run_lookup_prog()`, `drop_on_lookup()`, and `run_multi_prog_lookup()` are the key orchestration entry points.
