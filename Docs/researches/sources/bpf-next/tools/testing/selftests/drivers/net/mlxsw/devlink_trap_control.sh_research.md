# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_control.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_control.sh`
- Purpose: broad catalog test for control-plane traps, mapping named traps to crafted packet stimuli.
- Key symbols/config: most functions are thin wrappers over `devlink_trap_stats_test()`. Packet generation is encoded in helper payload builders such as `lacp_payload_get()`, `lldp_payload_get()`, `mld_payload_get()`, `icmpv6_header_get()`, `ipv4_router_alert_get()`, and `ipv6_router_alert_get()`. `ptp_*` tests are gated by `mlxsw_only_on_spectrum`.
- Dependencies/integration: sources `lib.sh`, `devlink_lib.sh`, and local `mlxsw_lib.sh`; relies heavily on `MZ`, `mac_get`, and routing topology setup.
- Risks/study notes: this file is valuable as a trap-name-to-packet cookbook. It also contains several hand-built hex payloads and some visible argument typos in a few UDP generators, so it is a good candidate for careful audit if a specific trap case behaves oddly.
