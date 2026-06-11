# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_drops.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_drops.sh`
- Purpose: exercises L3 drop traps for malformed or forbidden routed traffic.
- Key symbols/config: `ping_check()` first proves normal forwarding is not spuriously trapped. Individual tests cover non-IP frames, unicast DIP over multicast DMAC, loopback src/dst, multicast src, limited broadcast src, corrupted IP headers, reserved IPv6 multicast scopes, blackhole routes/nexthops, and transient ingress/egress RIF disable cases.
- Dependencies/integration: uses router topology plus `tc` filters, raw payload constructors (`ipv4_payload_get()`, `ipv6_payload_get()`), and devlink trap helpers.
- Risks/study notes: several tests depend on transient state during RIF teardown (`irif_disabled_test()`, `erif_disabled_test()`), which makes them timing-sensitive. Hand-built packets and visible small typos make this a high-value audit target.
