# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_range_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_range_scale.sh`
- Purpose: Spectrum-2 wrapper that maps a generic port-range scale test onto the `port_range_registers` resource.
- Key symbols/config: `port_range_get_target()` returns exact resource size or size+1 for failure tests.
- Dependencies / study notes / risks: sources `../port_range_scale.sh`; standalone value is mainly documenting which devlink resource bounds this feature on Spectrum-2.
