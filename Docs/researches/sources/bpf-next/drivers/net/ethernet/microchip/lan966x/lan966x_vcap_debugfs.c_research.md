# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_debugfs.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_debugfs.c`
- Purpose: VCAP port-state introspection helpers, printing how each port is configured for IS1/IS2/ES0 lookup/key selection.
- Important symbols: `lan966x_vcap_is1_port_keys()`, `lan966x_vcap_is2_port_keys()`, `lan966x_vcap_es0_port_keys()`, and exported `lan966x_vcap_port_info()`.
- Dependencies/configuration: `vcap_output_print`, register reads from `ANA_VCAP_CFG`, `ANA_VCAP_S1_CFG`, `ANA_VCAP_S2_CFG`, `REW_PORT_CFG`, plus `lan966x_vcap_ag_api.h` and VCAP admin metadata.
- Integration role: diagnostic surface for understanding how per-port VCAP parsing is programmed, which is useful when debugging TC/PTP/offload behavior.
- Risks/study notes: this file is observational only, but manual decode logic can drift from hardware semantics; the IS2 IPv6 print path and duplicated strings (`"ipv6_tcp_udp ipv6_tcp_udp"`, `"ipv4_tcp_udp ipv4_tcp_udp"`) look typo-prone and worth verifying against the actual selector encoding.
