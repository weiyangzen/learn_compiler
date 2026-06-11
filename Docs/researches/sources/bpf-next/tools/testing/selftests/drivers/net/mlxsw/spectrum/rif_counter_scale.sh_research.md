# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/rif_counter_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/rif_counter_scale.sh`
- Purpose: Spectrum-1 target calculator for RIF counter scale; same policy as the Spectrum-2 variant.
- Key symbols/config: `rif_counter_get_target()` balances free `rifs` against `counters rif / 20` and skips overflow when counters exceed possible host RIFs.
- Dependencies / study notes / risks: sources `../rif_counter_scale.sh`; identical visible arithmetic means any generation difference is elsewhere, not in this wrapper.
