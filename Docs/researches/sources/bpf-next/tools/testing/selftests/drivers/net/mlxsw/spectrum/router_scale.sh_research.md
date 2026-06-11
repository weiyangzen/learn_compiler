# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/router_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/router_scale.sh`
- Purpose: Spectrum-1 router-scale target calculator based on the `kvd hash_single` partition rather than total KVD.
- Key symbols/config: `router_get_target()` returns `85%` of `devlink_resource_size_get kvd hash_single`, or `+1` for overflow.
- Dependencies / study notes / risks: sources `../router_scale.sh`; this file is one visible example of generation-specific resource accounting differences.
