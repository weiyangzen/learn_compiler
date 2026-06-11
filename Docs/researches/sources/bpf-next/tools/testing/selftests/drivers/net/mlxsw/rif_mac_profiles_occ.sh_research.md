# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles_occ.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles_occ.sh`
- Purpose: tests occupancy transitions for RIF MAC profiles: profile replacement, consolidation by sharing a MAC, and failure when trying to replace a shared profile while the resource is full.
- Key symbols/config: `create_max_rif_mac_profiles`, `rif_mac_profile_replacement_test`, `rif_mac_profile_consolidation_test`, `rif_mac_profile_shared_replacement_test`; uses `devlink ... rif_mac_profiles occ` as the main assertion surface.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; disables IPv6 to avoid implicit link-local RIF creation, and performs `devlink_reload` in cleanup to clear test-created RIFs/profiles. This is strongly resource-stateful and assumes reload is safe/available.
