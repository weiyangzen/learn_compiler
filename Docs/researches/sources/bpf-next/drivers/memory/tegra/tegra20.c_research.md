# Research: sources/bpf-next/drivers/memory/tegra/tegra20.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra20.c`
Purpose: Tegra20 MC SoC description plus Tegra20-specific reset control, interrupt decoding, ICC tagging/aggregation, and a debugfs-backed statistics sampler.

Important symbols/configuration:
- `tegra20_mc_clients[]`: client ID/name table for older Tegra20 MC.
- `tegra20_mc_resets[]` and `tegra20_mc_reset_ops`: hot-reset, DMA block/unblock, idle-status, and reset-status support using Tegra20-specific register layout.
- `tegra20_mc_icc_*()`: ICC set/aggregate/translate hooks. ISO clients are inferred by client name prefix (`display*`, `vi*`); ISO peak BW is scaled by 300%.
- Statistics subsystem:
  - `struct tegra20_mc_stat_gather`, `struct tegra20_mc_client_stat`
  - `tegra20_mc_stat_gather()`, `tegra20_mc_collect_stats()`
  - `tegra20_mc_stats_show()` creates a `stats` debugfs seqfile with per-client utilization/arbitration metrics.
- `tegra20_mc_handle_irq()`: decodes EMEM decode, GART, and security violations into human-readable logs using client IDs and status registers.
- `tegra20_mc_soc`: final SoC descriptor.

Dependencies:
- `dt-bindings/memory/tegra20-mc.h`
- Common MC helpers and error-name tables from `mc.h`
- Debugfs seqfile helpers and shared IRQ framework.

Integration role:
- Supplies the oldest MC backend in this subset, including unique per-client stats gathering that later SoCs do not expose here.
- Its ICC ops are referenced by the Tegra20 EMC driver for bandwidth aggregation rules.

Risks:
- Stats collection is serialized by a global mutex and sleeps for `MC_STAT_SAMPLE_TIME_USEC`; frequent reads can be intrusive.
- IRQ decoding indexes `mc->soc->clients[id]` directly from status bits, so correctness depends on the hardware ID space matching the table.
- Name-prefix-based ISO tagging is simple but fragile if client naming changes.

Study notes:
- This file shows the older Tegra MC model before SID override and firmware-assisted bandwidth management.
- The stats code is notable because it turns obscure arbitration counters into per-client percentages for debugfs.
