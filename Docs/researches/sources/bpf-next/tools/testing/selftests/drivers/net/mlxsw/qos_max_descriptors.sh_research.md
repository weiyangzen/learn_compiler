# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_max_descriptors.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_max_descriptors.sh`
- Purpose: stress test for maximum egress descriptor usage, ensuring the driver does not over-constrain the hardware descriptor pool.
- Key symbols/config: Spectrum-2+ only via `mlxsw_only_on_spectrum 2+`. It programs large ingress/egress pools, QoS maps, ETS/TBF shaping, then sends many very small packets and estimates descriptor consumption from `tc_transmit_queue_tc_1` bytes divided by cell size. `mlxsw_max_descriptors_get()` supplies the chip-specific denominator.
- Dependencies/integration: uses `devlink_lib.sh`, local `mlxsw_lib.sh`, defer-style pool restoration, and traffic generation helpers.
- Risks/study notes: this is a saturation test with heuristic accounting, not an exact descriptor oracle. The important assertion is “at least 85% of theoretical max with no `tc_no_buffer_discard_uc_tc_1` drops.”
