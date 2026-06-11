# Research: sources/bcc/examples/networking/vlan_filter/test_setup.sh

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/vlan_filter/test_setup.sh`
- Purpose: elaborate shell harness to build namespaces, VLAN-aware bridges, VXLAN links, and veth topology for the VLAN/VXLAN tracing example.
- Key symbols/config: creates six namespaces, multiple bridges (`brx`, `bry`, `brvx`, `brvy`, `brjx`, `brjy`), VLAN filtering rules, and VXLAN ID 10.
- Integration/risk/study notes: operational scaffolding only; assumes root and several legacy tools (`ifconfig`, `brctl`).
