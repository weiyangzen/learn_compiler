# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_vid_1.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_vid_1.sh`
Purpose: verifies VLAN ID 1 works as an ordinary routed VLAN on both hosts and router ports.

Important symbols/configuration: each host gets a VLAN upper `.1` inside a VRF; router creates physical `$rp1/$rp2` plus VLAN uppers `$rp1.1/$rp2.1` and assigns IPv4/IPv6 addresses there.

Dependencies: `lib.sh` VLAN and VRF helpers, `ip link add link ... type vlan id 1`.

Integration role: specific regression for special-case handling of VID 1, which is often treated differently by bridge/switch defaults.

Risks/study notes: because VLAN 1 is commonly default/native, this test is valuable for spotting accidental filtering or implicit membership bugs.
