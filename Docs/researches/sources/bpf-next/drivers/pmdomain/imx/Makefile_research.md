# Research: sources/bpf-next/drivers/pmdomain/imx/Makefile

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/Makefile`
- **Purpose:** Build wiring for i.MX PM-domain drivers.
- **Important symbols/configuration:** `gpc.o` behind `CONFIG_HAVE_IMX_GPC`; `gpcv2.o`, `scu-pd.o`, `imx8m-blk-ctrl.o`, `imx8mp-blk-ctrl.o`, `imx93-pd.o`, `imx93-blk-ctrl.o` selected by SoC/domain Kconfig symbols.
- **Dependencies:** Mirrors the Kconfig choices; `imx93-pd.o` is keyed directly off `CONFIG_SOC_IMX9`, while `imx93-blk-ctrl.o` uses `CONFIG_IMX9_BLK_CTRL`.
- **Integration role:** Shows the provider layering: base GPC/SCU/SRC slice providers plus block-controller subdomain providers.
- **Risks:** `imx93-pd.o` building directly from SoC selection means source-slice provider presence is broader than block-controller support.
- **Study notes:** Useful for mapping which source files form each SoC stack before reading code.
