# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profile_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profile_scale.sh`
- Purpose: shared helper for exhausting the `rif_mac_profiles` resource by creating VLAN RIFs with distinct MAC addresses.
- Key symbols/config: `rif_mac_profiles_create` batches `ip link add ... address ... type vlan` plus `address add`; `rif_mac_profile_test` queries `devlink -j resource show` and checks `.name=="rif_mac_profiles"` occupancy via `jq`.
- Dependencies / study notes / risks: standalone helper sourced by profile-specific wrappers; expects `check_err_fail`, `NETIFS`, and `DEVLINK_DEV`. MAC generation uses decimal arithmetic in byte fields (`00:$m:...`), so scale is implicitly bounded by valid test targets.
