# Research: sources/bpf-next/drivers/bus/imx-weim.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/imx-weim.c`
- Purpose: WEIM/EIM controller setup for several i.MX generations. It programs chip-select timing registers from device-tree child nodes, optional burst-clock modes, and dynamically populates child devices.
- Important symbols: `struct imx_weim_devtype`, `weim_timing_setup()`, `imx_weim_gpr_setup()`, `weim_parse_dt()`, OF dynamic notifier `of_weim_notify`.
- Dependencies/integration: driven entirely by OF data (`ranges`, `fsl,weim-cs-timing`, `reg`), clock enable, MMIO writes, optional syscon GPR programming on imx50/imx6q-class hardware.
- Risks/study notes: chip-select timing conflicts are explicitly rejected if multiple child nodes try to program the same CS differently. The `ranges`→GPR mapping uses literal values that read as octal constants (`05`, `033`, etc.), worth checking carefully when auditing intent. Dynamic OF reconfiguration is supported, so runtime node add/remove matters here.
