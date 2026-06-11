# Research: sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/basic_qos.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/basic_qos.sh`
- Purpose: tests Ocelot QoS classification by port default priority, trusted VLAN PCP, and DSCP mappings for IPv4 and IPv6.
- Important symbols/config: fixed 4-port topology, `dcb app` for default/dscp priority config, VLAN 100 with ingress/egress QoS maps, ethtool per-TC counters `rx_green_prio_<tc>`.
- Integration role: sends pings with configured TOS or VLAN PCP and checks hardware counters on `swp1` for expected traffic class.
- Dependencies: `tc_common.sh`, `lib.sh`, `dcb`, `ethtool`, `ping`.
- Risks: assumes Ocelot-specific counter names; DSCP-to-TC expectations are partly driven by current DCB config, so cleanup matters.
- Study notes: good functional map of the ingress classification precedence being tested: VLAN PCP vs DSCP vs port default.
