# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-eth-type-change.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-eth-type-change.sh`
Purpose: verify bond device Ethernet type/flags remain correct when enslaved bonds temporarily change type through non-Ethernet membership. Important helpers are `bond_test_enslave_type_change()` and `bond_check_flags()`, which expect both `MASTER` and `SLAVE` flags after bouncing through `nlmon` and nested bonds. Risk/study note: the type-change trigger suppresses stderr on the enslave/nomaster operations, so diagnosis is intentionally minimal.
