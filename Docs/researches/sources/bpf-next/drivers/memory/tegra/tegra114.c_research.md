# Research: sources/bpf-next/drivers/memory/tegra/tegra114.c

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra114.c`
Purpose: Tegra114 SoC descriptor file for the MC/SMMU stack. It is primarily static data: client tables, SWGROUP routing, reset lines, interrupt masks, and the final `tegra114_mc_soc` descriptor.

Important symbols/configuration:
- `tegra114_mc_clients[]` maps memory-client IDs to names, SMMU bits, SWGROUPs, and latency-allowance registers/defaults.
- `tegra114_swgroups[]` and `tegra114_groups[]` define SMMU groupings, including a `drm` aggregation.
- `tegra114_mc_resets[]` describes hot-reset control/status bits for clients.
- `tegra114_mc_soc` binds everything together: address width, atom size, interrupt masks, reset ops, shared `tegra30_mc_ops`, and generic error register layout.

Dependencies/integration:
- Consumed by `mc.c` through the DT match table and SoC hook system.
- Relies on public DT bindings for reset IDs and SWGROUP enums.

Risks:
- Almost all behavior is data-driven here; any bad client ID, LA default, or SMMU register bit quietly misroutes bandwidth/QoS or access control.
- No runtime validation ensures client tables match hardware.

Study notes:
- Treat this as a hardware description table, not procedural logic.
- The repeated `.regs.la` and `.regs.smmu` entries are the important payload.
