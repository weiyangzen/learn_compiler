# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_scale.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_scale.sh`
- Purpose: helper library for exercising physical-port resource scale via `devlink port split`.
- Key symbols/config: `split_all_ports()` discovers splittable ports and splits each by its lane count; `port_test()` compares resulting `physical_ports` resource occupancy against an expected maximum.
- Dependencies/integration: expects shared `DEVLINK_DEV`, `check_err_fail`, and cleanup orchestration from the caller.
- Risks/study notes: cleanup depends on tracking the derived split-port names in `unsplit[]`. This is a resource-occupancy helper, not a standalone test.
