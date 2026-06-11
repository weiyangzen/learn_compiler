# Research: sources/bpf-next/drivers/pmdomain/imx/Kconfig

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/Kconfig`
- **Purpose:** Kconfig menu for i.MX PM-domain providers and block-controller helpers.
- **Important symbols/configuration:** `IMX_GPCV2_PM_DOMAINS` selects `PM_GENERIC_DOMAINS` and `REGMAP_MMIO`; `IMX8M_BLK_CTRL` and `IMX9_BLK_CTRL` are hidden bools enabled from SoC selections plus genpd support; `IMX_SCU_PD` enables the SCFW-backed provider.
- **Dependencies:** `ARCH_MXC`, `SOC_IMX*`, `PM`, `COMMON_CLK`, `IMX_SCU`, and compile-test/OF conditions.
- **Integration role:** Controls which provider objects from the `imx/Makefile` are built and whether genpd/OF support is pulled in for those drivers.
- **Risks:** Feature selection is partly implicit via `default` rules; missing `PM_GENERIC_DOMAINS`/clock prerequisites would silently suppress build targets.
- **Study notes:** `IMX8M_BLK_CTRL` and `IMX9_BLK_CTRL` are helper layers on top of generic domains, not standalone PM stacks.
