# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mld.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mld.sh`
State-machine test suite for MLDv2 source filtering using raw hex-encoded control packets (`MZPKT_*`) and helpers like `brmcast_check_sg_entries`, `brmcast_check_sg_state`, and `brmcast_check_sg_fwding`; it exercises include/exclude transitions, allow/block, timeout behavior, star-exclude auto-add, and per-VLAN snooping query behavior after STP changes. Dependencies are `lib.sh`, `jq`, `ip`, and Mausezahn; visible risk: `mldv2inc_is_exclude_test` references `X`/`Y` that are only local inside `mldv2exclude_prepare`, suggesting an actual script bug, and many assertions are timer-driven.
