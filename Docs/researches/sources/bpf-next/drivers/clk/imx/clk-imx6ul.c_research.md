# Research: sources/bpf-next/drivers/clk/imx/clk-imx6ul.c

Source group: `group-001103-3f158d7378c1`
Grouped report: `Docs/researches/groups/group-001103-3f158d7378c1_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx6ul.c`
- Purpose: shared clock implementation for i.MX6UL and i.MX6ULL, with per-variant branches for SIM vs EPDC/ESAI blocks, ENET ref muxing, and differing peripheral gates.
- Important symbols/config: SoC probes `clk_on_imx6ul()` / `clk_on_imx6ull()`; large selector tables for CA7 secondary, periph, GPMI/BCH, SAI, SIM/EPDC, ENFC, LCDIF, CAN, and ENET GPR muxes; ENET pad-source tables `enet1_ref_sels_table[]` / `enet2_ref_sels_table[]`; `imx6ul_clocks_init()` builds both anatop and CCM portions.
- Dependencies: OF/iomap, DT bindings `imx6ul-clock.h`, IOMUXC GPR syscon support, common clock framework, local IMX helpers including GPR muxes and MMDC handshake masking, plus optional USB PHY support.
- Integration role: provides the UL/ULL onecell clock provider and boot-time policy for AHB/periph switching, perclk source, ENET ref clocks, CSI rate, CAN parent, SIM/EPDC parent, ENFC parent, and ENET pad-output selection.
- Risks: mixed UL/ULL branching makes the file easy to misread; several parent/rate updates are unchecked; some visible naming/parent choices should be verified, notably `IMX6UL_CLK_LDB_DI1_DIV_*` being derived from `"qspi1_sel"` and the absence of a visible `IMX6UL_CLK_LDB_DI1_SEL` registration in this excerpt.
- Study notes: study it as one file serving two close-but-not-identical SoCs. The late AHB/periph source switch is a key boot-time safety sequence, not just a cosmetic default.
