# Research: sources/bpf-next/drivers/powercap/dtpm.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/powercap/dtpm.c`
- Purpose/integration: core Dynamic Thermal Power Management framework built on powercap; creates hierarchical virtual/leaf zones, propagates power limits downward by child weight, aggregates live power upward, and exposes one `"dtpm"` control type.
- Key points/risks: `dtpm_register()` only allows a single root and forbids leaf-ops on parent nodes; `__set_power_limit_uw()` distributes limits proportionally using fixed-point weights and preserves exact min/max boundary restores. Tree construction from `struct dtpm_node` tolerates missing backend branches by warning and continuing, so resulting hierarchies may be partial rather than all-or-nothing.
