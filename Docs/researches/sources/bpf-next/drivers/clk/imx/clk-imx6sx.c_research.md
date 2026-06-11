# Research: sources/bpf-next/drivers/clk/imx/clk-imx6sx.c

Source group: `group-001103-3f158d7378c1`
Grouped report: `Docs/researches/groups/group-001103-3f158d7378c1_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx6sx.c`
- Purpose: full clock-tree definition for i.MX6SX, including display, ENET, M4, QSPI, GPU, SAI/ESAI, and PCIe-related clocks, plus board-default clock programming after registration.
- Important symbols/config: broad selector tables (`enet_*`, `m4_*`, `lcdif*_*`, `qspi*_*`, `gpu_*`, `vid_*`, `cko*_*`); `share_count_*` refcounts for shared CCGR bits; `imx6sx_clocks_init()`; runtime DT probe of `/soc/bus@2200000/spba-bus@2240000/lcdif@2220000` to decide whether LCDIF1 parents were already assigned.
- Dependencies: OF/iomap, DT bindings `imx6sx-clock.h`, common `clk_hw` APIs, local IMX clock helpers, and optional USB PHY support.
- Integration role: installs the onecell provider and then programs operational defaults: EIM slow clock, LCDIF1 parent policy, LVDS/PCIe source, ENET AHB/reference clocks, audio tree rates, VADC parent, CAN parent, GPU source, and QSPI parents.
- Risks: the hard-coded LCDIF1 device-tree path is brittle; many policy changes happen after provider registration and mostly ignore return codes; shared-gate refcount correctness matters because multiple logical clocks map to one CCGR bit.
- Study notes: read the file as “registration first, policy second.” The post-init section is not incidental; it defines expected board behavior for several major subsystems.
