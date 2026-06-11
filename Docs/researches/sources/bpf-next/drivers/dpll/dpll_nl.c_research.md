# Research: sources/bpf-next/drivers/dpll/dpll_nl.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/dpll_nl.c`
Purpose: auto-generated generic-netlink family description and attribute validation tables derived from `Documentation/netlink/specs/dpll.yaml`. Important symbols/config: nested `nla_policy` tables, `dpll_nl_ops[]`, multicast group `"monitor"`, and `struct genl_family dpll_nl_family` with `parallel_ops = true`. Integration/risk: binds netlink command numbers to the handwritten handlers in `dpll_netlink.c`; any spec drift between generated policies/UAPI and handwritten attribute handling will become a runtime contract bug.
