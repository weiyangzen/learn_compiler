# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_scale.sh`
- Purpose: Spectrum-2 wrapper for physical-port scale testing.
- Key symbols/config: `port_get_target()` uses `devlink_resource_size_get physical_ports`.
- Dependencies / study notes / risks: sources `../port_scale.sh`; no additional behavior beyond target derivation.
