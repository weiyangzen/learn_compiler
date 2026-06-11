# Research: sources/bpf-next/drivers/gpu/drm/tegra/nvdec.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/nvdec.c`
- Purpose: NVDEC engine driver with two boot paths: Falcon firmware boot for Tegra210/186/194 and RISC-V bootrom flow for Tegra234. Also handles host1x/DRM client registration, clocks, reset, runtime PM, and firmware DMA buffer allocation.
- Important symbols: `nvdec_boot_falcon()`, `nvdec_boot_riscv()`, `nvdec_wait_debuginfo()`, `nvdec_load_falcon_firmware()`, runtime PM callbacks, `nvdec_config`, probe/remove paths.
- Dependencies/integration: uses `falcon.*` helpers, `riscv.*` helpers, host1x channel/syncpoint, stream-ID programming via `vic.h` register macros, Tegra memory-controller carveout API for RISC-V images, and shared-domain allocation via `tegra_drm_alloc/free()`.
- Risks/study notes: runtime resume is effectively the boot sequence. Shared-domain firmware allocation requires an extra `dma_map_single()` solely to obtain a physical address for cache maintenance. Probe always calls `falcon_exit()` on remove even for RISC-V configs; that is harmless only because `falcon_init()` is skipped and `falcon_exit()` just conditionally releases firmware.
- Study focus: distinguish the two firmware models clearly: Falcon parses container images itself, while RISC-V relies on DT-provided descriptor offsets and bootrom DMA registers.
