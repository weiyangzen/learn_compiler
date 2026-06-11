# Research: sources/bpf-next/tools/testing/selftests/net/rds/config.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rds/config.sh`
- Purpose and role: helper for mutating kernel `.config` to meet RDS selftest prerequisites and optionally enable focused gcov coverage for `net/rds`.
- Important symbols and dependencies: option parsing for `-g` and `-c`, repeated `scripts/config` calls enabling `CONFIG_RDS`, `CONFIG_RDS_TCP`, `CONFIG_NET_NS`, `CONFIG_VETH`, `CONFIG_NET_SCH_NETEM`, disabling modules, and toggling `CONFIG_GCOV_KERNEL`/`GCOV_PROFILE_RDS`.
- Risks and study notes: assumes invocation from a kernel source tree with `scripts/config`; it mutates config state directly and does not build. The test suite expects these exact config decisions later in `run.sh`.
