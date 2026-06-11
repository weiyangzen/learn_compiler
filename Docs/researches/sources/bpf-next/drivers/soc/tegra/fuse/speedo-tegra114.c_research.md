# Research: sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra114.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra114.c`
Purpose: Tegra114 speedo/process classification from fused values and SKU/revision tables.

Important symbols/configuration:
- Threshold tables `soc_process_speedos` and `cpu_process_speedos`.
- `rev_sku_to_speedo_ids()` maps SKU to `cpu_speedo_id`, `soc_speedo_id`, and threshold index; A01 revision can downgrade CPU speedo ID based on extra fuse bits at `0x26c/0x270`.
- `tegra114_init_speedo_data()` reads speedo fuses, applies thresholds, and writes `cpu_process_id` / `soc_process_id`.

Dependencies:
- Early fuse reads via `tegra_fuse_read_early()`.
- Shared `tegra_sku_info`.

Integration role:
- Fills fields later used for logging, voltage policy, and SoC characterization.

Risks:
- Unknown SKU falls back to IDs/process threshold 0 with only an error log.
- Threshold tables are tiny and hardcoded; process binning is entirely table-driven.

Study notes:
- Tegra114 uses a simple two-corner classification compared with the more complex Tegra30/Tegra210 paths.
