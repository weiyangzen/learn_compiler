# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mlxsw_lib.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mlxsw_lib.sh`
- Purpose: small local helper library for chip identification and feature gating.
- Key symbols/config: derives `MLXSW_CHIP` and `MLXSW_SPECTRUM_REV` from `devlink dev info`; exposes `mlxsw_on_spectrum()`, `mlxsw_only_on_spectrum()`, and `mlxsw_max_descriptors_get()`.
- Dependencies/integration: depends on `DEVLINK_DEV`, `jq`, and `log_test_xfail` from surrounding harness code.
- Risks/study notes: revision parsing assumes the driver string format `mlxsw_spectrum*`. The descriptor-capacity table is hard-coded and feeds later resource-stress tests.
