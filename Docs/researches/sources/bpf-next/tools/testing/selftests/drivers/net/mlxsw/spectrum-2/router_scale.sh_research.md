# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/router_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/router_scale.sh`
- Purpose: Spectrum-2 router-scale target calculator using total `kvd` resource rather than a Spectrum-1-specific partition.
- Key symbols/config: `router_get_target()` returns `85%` of `devlink_resource_size_get kvd` for success mode and `+1` for overflow.
- Dependencies / study notes / risks: sources `../router_scale.sh`; the `85%` safety factor is the visible policy choice to avoid exhausting the resource too aggressively during nominal runs.
