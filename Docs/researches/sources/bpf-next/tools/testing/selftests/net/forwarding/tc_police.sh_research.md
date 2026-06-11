# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_police.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_police.sh`
Purpose: exercises tc police action for byte-rate, packet-rate, shared policers, mirroring of conform traffic, and MTU-based policing.

Important symbols/configuration: routed 3-leg topology with `$h2` as primary sink and `$h3` as mirror sink. `police_common_test()` and `police_pps_common_test()` compute effective rate from tc counters after 10 seconds of constant `mausezahn` UDP load; `police_shared_test()` reuses policer `index 10` across ingress and egress rules. `police_mtu_common_test()` verifies `overlimits` and conform forwarding counts for packets above/below `mtu 1042`.

Dependencies: `tc_common.sh`, `lib.sh`, tc police action, `mausezahn`.

Integration role: one of the main policing validation suites, covering both byte and packet accounting plus action chaining.

Risks/study notes: rate tolerances are fairly wide at ±10%; mirroring tests use `drop/pipe` so exceeded traffic is dropped while conform traffic is mirrored, which is easy to misread if only looking at sink counters.
