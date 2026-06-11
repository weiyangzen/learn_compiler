# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_counter_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_counter_scale.sh`
- Purpose: shared helper library for RIF counter scale tests; mass-creates VLAN RIFs, enables `l3_stats`, and optionally validates counters with sampled traffic.
- Key symbols/config: `rif_counter_addr4`/`rif_counter_addr4pfx` synthesize `/30` subnets; `rif_counter_test` writes `stats set dev $h2.$i l3_stats on` to `RIF_COUNTER_BATCH_FILE`; `rif_counter_traffic_test` sends packets to descending powers of two and polls `hw_stats_get l3_stats`.
- Dependencies / study notes / risks: expects caller-supplied `NETIFS`, `MZ`, `busywait`, `check_err_fail`, and cleanup orchestration; not standalone. Batch-file creation and repeated VLAN creation can stress shell/runtime limits at high targets.
