# Research: sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra210.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra210.c`
Purpose: Tegra210 speedo initialization with fuse-revision-dependent formulas.

Important symbols/configuration:
- `get_speedo_revision()` derives a 3-bit speedo revision from spare bits 2..4.
- `rev_sku_to_speedo_ids()` maps SKU/revision to CPU/GPU/SoC speedo IDs.
- `tegra210_init_speedo_data()` reads multiple speedo words, chooses one of three conversion paths depending on speedo revision, validates positive results, and classifies GPU/CPU/SoC process IDs via `get_process_id()`.

Dependencies:
- Early fuse access, spare-bit access, `tegra_sku_info`.

Integration role:
- Supplies both raw speedo values and process IDs for Tegra210 consumers.

Risks:
- `speedo_rev` parameter is accepted by `rev_sku_to_speedo_ids()` but not actually used inside the function.
- Unknown SKUs fall back to default IDs with logged errors.
- `get_process_id()` can return `-EINVAL`; callers store that directly into process ID fields.

Study notes:
- The conversion formulas for revision 2 and fallback values for older revisions are central to understanding Tegra210 binning.
