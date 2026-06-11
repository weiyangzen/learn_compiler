# Research: sources/bpf-next/drivers/soc/imx/Makefile

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/imx/Makefile`
- Purpose: build rules for i.MX SoC drivers.
- Important symbols/config: legacy `soc-imx.o` only on `CONFIG_ARM`; `soc-imx8m.o`; `imx93-src.o soc-imx9.o`.
- Dependencies/integration: mixes initcall-only SoC registration with one tiny platform-population helper.
- Risks/study notes: `soc-imx.o` is excluded from ARM64-only builds by the `ifeq ($(CONFIG_ARM),y)` gate.
