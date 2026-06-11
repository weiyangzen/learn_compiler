# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/one_armed_router.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/one_armed_router.sh`
- Purpose: tests “one-armed router” behavior where forwarding should remain in hardware while packets are also trapped for loopback/redirect handling.
- Key symbols/config: bridge `br0` holds both subnets. `fwd_mark_ipv4()` / `fwd_mark_ipv6()` install software-only and hardware-only flower counters to distinguish trapping, software forwarding, and hardware forwarding.
- Dependencies/integration: uses routed bridge topology from shared libs plus `tc_common.sh`.
- Risks/study notes: disabling `accept_redirects` avoids host-stack side effects. The test is valuable because it asserts simultaneous trap + ASIC forward semantics.
