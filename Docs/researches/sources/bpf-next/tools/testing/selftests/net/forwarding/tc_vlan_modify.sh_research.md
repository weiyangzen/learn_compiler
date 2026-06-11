# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_vlan_modify.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_vlan_modify.sh`
Purpose: tests `action vlan modify id` on ingress and egress to bridge traffic between otherwise isolated VLANs.

Important symbols/configuration: hosts use VLAN 85 and 65 respectively; bridge `br0` is configured to allow both VLANs on both ports, but forwarding initially fails because endpoints live on different VLAN IDs. `vlan_modify_ingress()` and `vlan_modify_egress()` install flower rules that rewrite tags on both switch ports and then re-run IPv4/IPv6 pings.

Dependencies: `lib.sh`, tc clsact/filter support, bridge VLAN configuration.

Integration role: validates that tc VLAN ID rewrite can transparently bridge differently-tagged endpoints.

Risks/study notes: the bridge already permits both VLANs, so the tc rewrite is the only missing piece; this isolates tag mutation semantics from bridge membership issues.
