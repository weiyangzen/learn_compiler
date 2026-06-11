# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_mac_profile_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_mac_profile_scale.sh`
- Purpose: Spectrum-2 wrapper for `rif_mac_profiles` scale tests.
- Key symbols/config: `rif_mac_profile_get_target()` uses `devlink_resource_size_get rif_mac_profiles` with `+1` overflow.
- Dependencies / study notes / risks: sources `../rif_mac_profile_scale.sh`; pure target-selection shim.
