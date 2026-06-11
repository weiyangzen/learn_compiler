# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/mirror_gre_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/mirror_gre_scale.sh`
- Purpose: Spectrum-2 wrapper for generic GRE mirror scale testing, choosing the resource target from `span_agents`.
- Key symbols/config: `mirror_gre_get_target()` returns `devlink_resource_size_get span_agents` or `+1` for overflow mode.
- Dependencies / study notes / risks: sources `../mirror_gre_scale.sh`; this file only parameterizes resource sizing, leaving topology and test logic to the shared helper.
