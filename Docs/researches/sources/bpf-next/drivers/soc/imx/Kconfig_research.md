# Research: sources/bpf-next/drivers/soc/imx/Kconfig

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/imx/Kconfig`
- Purpose: Kconfig for i.MX SoC information/support drivers.
- Important symbols/config: `CONFIG_SOC_IMX8M` and `CONFIG_SOC_IMX9`; both select `SOC_BUS`, and i.MX8M may also select `ARM_GIC_V3` in one ARMv7 case.
- Dependencies/integration: these options build SoC-identification/platform-helper code rather than broad peripheral support.
- Risks/study notes: defaults favor native ARM64 MXC builds.
