# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/blackhole_routes.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/blackhole_routes.sh`
- Purpose: verifies blackhole routes are offloaded and packets are dropped in ASIC rather than trapped to the kernel.
- Key symbols/config: `blackhole_ipv4()` / `blackhole_ipv6()` install a blackhole route, add a `skip_hw` flower rule on `rp1` ingress, wait for route offload, then assert ping fails while the software-only filter sees zero packets.
- Dependencies/integration: uses forwarding/VRF helpers from `tc_common.sh` and `lib.sh`; relies on `busywait`, `wait_for_offload`, `ping_do`, `tc_check_packets`.
- Risks/study notes: the test proves “not dropped by kernel” indirectly via absence of kernel trap traffic on `rp1`; correctness depends on offload marking being visible before traffic is sent.
