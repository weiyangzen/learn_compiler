# Research: sources/bpf-next/drivers/peci/controller/Kconfig

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/peci/controller/Kconfig`
Kconfig for controller drivers, currently ASPEED and Nuvoton NPCM. `PECI_ASPEED` depends on OF/HAS_IOMEM/COMMON_CLK and ASPEED or COMPILE_TEST; `PECI_NPCM` depends on OF and selects `REGMAP_MMIO`. Integration role: this file binds hardware-specific transport drivers under the common PECI bus. Study note: controller dependencies are strongly DT/platform oriented, matching BMC SoC deployment.
