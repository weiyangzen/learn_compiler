# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb.sh`
Comprehensive bridge MDB selftest covering host entries, port entries, `(*,G)` / `(S,G)` semantics, large dump/flush behavior, forwarding, control-plane IGMP/MLD updates, and snooping-disable behavior; the main structure is `cfg_test`, `fwd_test`, `ctrl_test`, and `disable_test` on a VLAN-aware bridge with `mcast_snooping`, querier, and `tc` probes. It depends heavily on `lib.sh`, `tc_common.sh`, `bridge`, `ip`, `tc`, and Mausezahn; visible risks include likely typos/bugs (`bridge meb add`, `$swp` in `__cfg_test_port_l2`, `$src` in one error-path check), plus many sleep/timer-sensitive assertions, so it is a key reference for expected MDB user API behavior but not a minimal example.
