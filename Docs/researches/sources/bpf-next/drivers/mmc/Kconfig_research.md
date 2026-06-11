# Research: sources/bpf-next/drivers/mmc/Kconfig

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/Kconfig`
- Purpose: top-level Kconfig menu for the MMC/SD/SDIO subsystem.
- Important symbols/configuration: `menuconfig MMC` is the global feature gate, depends on `HAS_IOMEM`, and pulls in `drivers/mmc/core/Kconfig` plus `drivers/mmc/host/Kconfig`.
- Dependencies: build-time only; no runtime logic here.
- Integration role: this is the root switch that makes the core and host-driver menus visible and buildable.
- Risks/study notes: almost all later files are guarded directly or indirectly by `CONFIG_MMC`; read this alongside the two Makefiles to understand build composition.
