# Research: sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra30.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra30.c`
Purpose: Tegra30 speedo/process-bin logic, including package-dependent SKU handling.

Important symbols/configuration:
- Large threshold enum/table set indexed by `threshold_index`.
- `fuse_speedo_calib()` decodes LP/G speedos from `FUSE_SPEEDO_CALIB_0` and optionally patches in low bits from spare fuses when ATE version >= 26.
- `rev_sku_to_speedo_ids()` uses revision, SKU, and package ID from `FUSE_PACKAGE_INFO` to choose CPU/SOC speedo IDs and threshold table.
- `tegra30_init_speedo_data()` computes speedo values and derives process IDs, with fallback correction when out of range.

Dependencies:
- Early fuse reads, spare-bit reads, `tegra_sku_info`.

Integration role:
- Feeds Tegra30 core voltage policy with CPU/SOC speedo IDs and process bins.

Risks:
- Global `threshold_index` is mutable file state during init.
- Process ID assignment uses `i - 1`, so boundary behavior depends on tables being sorted and having sentinel maxima.
- Unknown package/SKU/revision cases degrade to default IDs with warnings.

Study notes:
- Package ID materially changes binning for the same SKU; that is the main complexity here.
