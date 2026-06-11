# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles.sh`
- Purpose: functional test for RIF MAC profile behavior during routed forwarding, ensuring source MAC on routed packets follows edited MAC profiles without corrupting unrelated RIFs.
- Key symbols/config: `h1_to_h2`, `h2_to_h1`, `smac_test`, `mac_profile_test`; uses `tc flower skip_sw` filters on router egress and host ingress to verify both hardware forwarding and expected source MAC after changing `$rp2` address.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, `devlink_lib.sh`; uses VRFs, static neighbor replacement, and `MZ`. Test is skipped when `devlink_resource_size_get rif_mac_profiles` equals 1, because shared-profile behavior would not be observable.
