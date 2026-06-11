# Research: sources/bpf-next/drivers/memory/tegra/mc.c

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/tegra/mc.c`
Purpose: common Tegra memory-controller driver. It provides DT match/probe flow, reset-controller registration, IRQ/error handling, timing-table loading for older SoCs, interconnect provider setup, and exported APIs for other Tegra drivers.

Important symbols/configuration:
- `devm_tegra_memory_controller_get()` is the main consumer-facing acquisition API.
- Reset handling is abstracted via `tegra_mc_reset_ops_common` and wrapped into Linux reset-controller ops (`tegra_mc_hotreset_*`).
- `tegra30_mc_handle_irq()` decodes MC fault interrupts, maps client IDs to names, reconstructs fault addresses, and logs direction/security/type.
- `tegra_mc_interconnect_setup()` registers an ICC provider where each MC client becomes a node feeding the MC aggregate node, which links to EMC.
- For Tegra30-era SoCs, `tegra30_mc_probe()` sets latency allowance defaults and loads EMEM timing tables keyed by RAM code.

Dependencies/integration:
- Depends on SoC descriptors (`tegra_mc_soc`) from per-SoC files, optional SMMU integration, common clock, debugfs, ICC, reset framework, and DT child timing tables.
- `tegra_mc_write_emem_configuration()` is used by EMC drivers during frequency transitions.

Risks:
- Error decoding is SoC-data-driven; missing masks or register offsets in `tegra_mc_soc` will produce misleading fault logs.
- Some subsystems are best-effort: ICC or SMMU setup failures log errors but do not abort probe.
- `tegra_mc_num_channel_enabled()` treats nonpositive channel-enable register values as “all channels enabled”; that fallback is intentionally loose.

Study notes:
- The core pattern is “table-driven SoC behavior”: the file is mostly infrastructure plus hooks into `mc->soc`.
- Pay attention to exported helpers; other Tegra drivers depend on them more than on MC internals.
