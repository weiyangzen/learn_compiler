# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_counter_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_counter_scale.sh`
- Purpose: Spectrum-2 target calculator for RIF counter scale tests, balancing available RIFs against available RIF counters.
- Key symbols/config: `rif_counter_get_target()` reads `rifs` and `counters rif`, subtracts current RIF occupancy, divides counters by 20 to account for ingress+egress counter KVD cost, then picks `min(max_rifs, max_cnts)`.
- Dependencies / study notes / risks: sources `../rif_counter_scale.sh`; overflow mode is suppressed (`0`) when counters exceed available hostable RIFs, to avoid meaningless “failure” coverage.
