# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rtnetlink.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rtnetlink.sh`
- Purpose: broad rtnetlink/selftest matrix for valid and invalid interface, bridge, VLAN, RIF, neighbor, nexthop, and reload scenarios, with emphasis on mlxsw acceptance/rejection and absence of kernel warnings.
- Key symbols/config: large `ALL_TESTS`; notable families include RIF lifecycle/refcount tests (`vlan_rif_refcount_test`, `subport_rif_refcount_test`), nexthop object/offload tests, bridge/VLAN deletion regressions, `bridge_locked_port_test`, and final `devlink_reload_test`.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; relies heavily on helper predicates like `wait_for_offload`, `wait_for_trap`, `busywait`, and shelling out to `ip`, `bridge`, `vconfig`, `bond`. Many tests use asynchronous offload indication as the oracle, so flakiness risk is mostly from timing and device state carry-over.
