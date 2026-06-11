# Research: sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra20.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra20.c`
Purpose: Tegra20 speedo extraction from spare fuse bits rather than simple 32-bit words.

Important symbols/configuration:
- Bit position macros for CPU/SOC speedo and redundant copies.
- `SPEEDO_ID_SELECT_*` macros choose the SoC speedo table from revision/SKU.
- `tegra20_init_speedo_data()` reconstructs speedo values bit-by-bit using `tegra_fuse_read_spare()`, multiplies by `SPEEDO_MULT`, and classifies CPU/SoC process corners.

Dependencies:
- Early spare-bit accessors and `tegra_sku_info`.

Integration role:
- Provides Tegra20-specific process IDs used by later policy code such as regulator coupling.

Risks:
- Redundant-bit OR logic assumes either main or redundant bit being set is sufficient.
- Process tables and selection logic are opaque and fixed; unknown combinations do not get explicit error handling beyond chosen defaults.

Study notes:
- This is the most bit-level speedo implementation in the subset.
