# Research: sources/bpf-next/net/bridge/br_stp_if.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_stp_if.c`
- Purpose: STP interface/control glue for enabling or disabling bridge/port STP, interacting with the optional userspace `bridge-stp` helper, and recalculating bridge/port identifiers and priorities.
- Important symbols/config: `br_init_port()`, `br_stp_enable_bridge()`, `br_stp_disable_bridge()`, `br_stp_enable_port()`, `br_stp_disable_port()`, `br_stp_set_enabled()`, `br_stp_change_bridge_id()`, `br_stp_recalculate_bridge_id()`, `br_stp_set_bridge_priority()`, `br_stp_set_port_priority()`, `br_stp_set_path_cost()`, `BR_STP_PROG`.
- Dependencies/integration/risk notes: couples STP mode transitions to FDB cleanup, multicast disable, offloaded ageing time, and netlink notifications. AUTO mode can switch ownership from kernel STP to a userspace helper, so debugging state requires knowing which controller is active.
