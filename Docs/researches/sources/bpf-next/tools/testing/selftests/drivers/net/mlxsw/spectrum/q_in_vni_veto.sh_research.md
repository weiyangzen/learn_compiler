# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/q_in_vni_veto.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/q_in_vni_veto.sh`
- Purpose: Spectrum-specific negative test that a VxLAN port cannot be configured under an 802.1ad bridge with VLAN membership.
- Key symbols/config: `create_vxlan_on_top_of_8021ad_bridge()` builds `br0` with `vlan_protocol 802.1ad`, adds `vx100`, enslaves both, then asserts `bridge vlan add vid 100 dev vx100 pvid untagged` fails and emits an extack mentioning `mlxsw_spectrum`.
- Dependencies / study notes / risks: sources `lib.sh`; simple up/down setup on two ports only. The grep on stderr is the key user-facing validation, not just failure status.
