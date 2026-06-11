# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/lag_lib.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/lag_lib.sh`
Shared LAG helper library for both bonding and team-style tests. Important pieces are `test_LAG_cleanup()` for uc/mc address propagation cleanup, namespace/topology constructors (`lag_setup2x2`, `lag_setup_network`, `lag_cleanup`), and bond recovery primitives (`create_bond`, `test_bond_recovery`). Risk/study note: state is global (`NAMESPACES`, `SWITCH`, `CLIENT`), so helpers are not reentrant.
