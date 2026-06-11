# Research: sources/bpf-next/drivers/gpu/drm/tegra/riscv.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/riscv.c`
- Purpose: helper for Tegra engines booted through an embedded RISC-V bootrom, including DT descriptor reads and bootrom DMA register programming.
- Important symbols: `tegra_drm_riscv_read_descriptors()`, `tegra_drm_riscv_boot_bootrom()`, local MMIO offsets like `RISCV_BCR_DMAADDR_*`, `RISCV_BR_RETCODE`.
- Dependencies/integration: uses OF properties for bootloader/OS manifest/code/data offsets and polls a bootrom return-code register for success.
- Risks/study notes: descriptor reader only fills manifest/code/data offsets even though the descriptor struct also has size fields; size is unused in visible code. Boot addresses are written shifted right by 8, matching hardware address granularity.
