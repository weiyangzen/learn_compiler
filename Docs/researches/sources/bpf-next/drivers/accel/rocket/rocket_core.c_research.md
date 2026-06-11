# Research: sources/bpf-next/drivers/accel/rocket/rocket_core.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_core.c`
- Purpose: per-core hardware bring-up/teardown for Rockchip NPU cores.
- Important symbols/configuration: reset IDs `srst_a`/`srst_h`, named MMIO resources `pc`, `cna`, `core`, DMA mask `40` bits, PM autosuspend setup, and `rocket_core_reset()`.
- Dependencies: platform resources, reset/clock bulk APIs, IOMMU group lookup, runtime PM, and `rocket_job_init()/fini()`.
- Integration role: turns a platform child device into a schedulable NPU core with mapped registers, PM policy, DMA settings, and job engine initialization.
- Risks: assumes resource names match DT, uses `iommu_group_get(dev)` without extra validation, and reset is a simple assert/deassert pulse with no post-check.
