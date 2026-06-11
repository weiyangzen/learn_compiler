# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower_scale.sh`
- Purpose: Spectrum-2 target calculator for flower-rule scale tests based on available flow counters.
- Key symbols/config: `tc_flower_get_target()` reads `counters flow`, subtracts current occupancy, divides by 2 because each rule consumes packet and byte counters, and returns `+1` for overflow.
- Dependencies / study notes / risks: sources `../tc_flower_scale.sh`; documents the coupling between flower scale and flow-counter resource availability on this generation.
