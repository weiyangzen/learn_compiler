# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/loopback.sh

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/loopback.sh`
Purpose: shell selftest for NIC loopback feature semantics using a flower rule on ingress ARP replies. Important flow is `loopback_test()`: install a drop/count filter, prove no self-hit before loopback, enable `ethtool -K ... loopback on`, confirm hits, disable loopback, and confirm hits stop increasing. Dependencies are `tc_common.sh`, forwarding `lib.sh`, `ethtool`, `tc`, and `$MZ`; integration role is validating a hardware feature toggle through observable tc filter counters. Risks/study notes: skip logic treats `loopback ... fixed` as unsupported, interface setup comes from sourced helpers, and counter assertions depend on packet-generator and driver timing.
