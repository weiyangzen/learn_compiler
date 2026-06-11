# Research: sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/vde.c

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/vde.c`
- **Purpose:** Core Tegra VDE platform driver: resource discovery, PM/powergating, interrupt handling, DMA buffer object allocation, SoC capability tables, and registration of the V4L2 layer.
- **Important symbols/config:** `tegra_vde_alloc_bo()` / `tegra_vde_free_bo()` allocate hardware-visible buffers with SG/IOMMU support; `tegra_vde_isr()` completes decode jobs from the sync-token interrupt; `tegra_vde_probe()` maps all register blocks, clocks, resets, IRQ, IRAM pool, IOMMU, runtime PM, secure BO, and V4L2 device.
- **Dependencies:** Depends on Tegra-specific powergate helpers, runtime PM, reset/clk frameworks, genalloc IRAM, IOMMU helpers, and the V4L2 init/deinit functions from `v4l2.c`. H.264 execution hooks come from `tegra_vde_h264_decode_run/wait`.
- **Integration role:** Supplies the long-lived device object consumed by the V4L2 layer. The SoC tables (`tegra124_vde_soc`, `tegra114_vde_soc`, `tegra30_vde_soc`, `tegra20_vde_soc`) define coded/decoded format availability and reference-pic-marking capability.
- **Risks:** PM paths are delicate: system suspend locks `vde->lock` and relies on `pm_runtime_force_suspend/resume`; remove/shutdown intentionally keep power state safe for reboot/bootloader behavior. Tegra124 advertises H.264 coded support but no decoded formats in this file, so open/use behavior depends on how upper layers cope with `num_decoded_fmts == 0`.
- **Study notes:** Error unwinding in `probe()` is worth tracing because it shows ownership order: IRAM -> IOMMU -> runtime PM -> secure BO -> V4L2. The distinction between GENPD vs legacy Tegra powergate behavior is handled in runtime suspend/resume.
