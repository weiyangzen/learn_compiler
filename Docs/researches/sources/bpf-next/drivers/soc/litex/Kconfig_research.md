# Research: sources/bpf-next/drivers/soc/litex/Kconfig

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/litex/Kconfig`
- Purpose: Kconfig for LiteX SoC support and its controller driver.
- Important symbols/config: hidden base symbol `LITEX`; user-facing `CONFIG_LITEX_SOC_CONTROLLER` depends on `OF` and `HAS_IOMEM` and selects `LITEX`.
- Dependencies/integration: establishes that other LiteX users should depend on `LITEX`.
- Risks/study notes: help text explicitly treats the controller driver as the common CSR-access anchor.
