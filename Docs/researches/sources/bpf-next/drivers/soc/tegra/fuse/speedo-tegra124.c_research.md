# Research: sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra124.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra124.c`
Purpose: Tegra124/Tegra132 speedo and process-bin initialization for CPU/GPU/SoC.

Important symbols/configuration:
- FUSE register offsets for CPU/SOC/GPU speedos and IDDQ values.
- `rev_sku_to_speedo_ids()` assigns CPU/SOC/GPU speedo IDs and threshold index from SKU.
- `tegra124_init_speedo_data()` reads speedos, rejects an unfused CPU speedo value, computes per-domain process IDs from threshold tables, and stores debug-visible GPU data.

Dependencies:
- Early fuse access and `tegra_sku_info`.

Integration role:
- Produces `cpu_speedo_value`, `gpu_speedo_value`, `cpu_process_id`, `gpu_process_id`, `soc_process_id`, and IDDQ data for later platform policy.

Risks:
- Unknown SKU only logs and keeps default IDs.
- Early return on zero CPU speedo leaves process fields unset beyond whatever defaults existed.
- Several defined offsets (`FUSE_SOC_SPEEDO_1`, `FUSE_SOC_SPEEDO_2`, `FUSE_FT_REV`) are present but unused in this file.

Study notes:
- GPU speedo is explicitly sourced from `FUSE_CPU_SPEEDO_2`, which is easy to miss.
