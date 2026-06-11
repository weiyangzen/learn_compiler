# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan.sh`
Purpose: tests routing through a VLAN-aware bridge with multiple self VLANs and runtime switching of which VLAN is the routed PVID.

Important symbols/configuration: host `h1` has VLANs `555` and `777`; `br1` initially has self VLAN `555 pvid untagged` plus self/non-self membership for `777`. `config_777()` moves PVID from 555 to 777, and `config_555()` restores it; `vlan()` sanity-checks add/remove of a non-PVID self VLAN 333.

Dependencies: `lib.sh`, `bridge vlan`, and common ping helpers.

Integration role: regression coverage for the bridge self VLAN state machine, especially whether L3 adjacency follows the currently active PVID.

Risks/study notes: the expected failures after `config_777()` are deliberate and confirm traffic pinned to `h1.555` no longer works while `h1.777` does; test is sensitive to bridge self VLAN semantics, not port VLAN filtering alone.
