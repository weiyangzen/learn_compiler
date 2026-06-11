# Research: sources/bpf-next/tools/testing/selftests/drivers/net/dsa/Makefile

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/Makefile`
Manifest for DSA wrappers around generic forwarding tests. It ships `forwarding.config`, re-exports the shared forwarding scripts as `TEST_INCLUDES`, and only lists the wrapper scripts plus `test_bridge_fdb_stress.sh`; `tc_taprio.sh` exists in-tree but is not in `TEST_PROGS`.
