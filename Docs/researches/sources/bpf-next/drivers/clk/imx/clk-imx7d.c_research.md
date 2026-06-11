# Research: sources/bpf-next/drivers/clk/imx/clk-imx7d.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx7d.c`
- Purpose: early boot clock-tree registration for i.MX7D CCM/ANATOP via `CLK_OF_DECLARE`, building the full common-clock hierarchy from oscillator inputs through PLLs/PFDs, root muxes/dividers, and peripheral gates.
- Important symbols/config: the many `*_sel[]` parent-name tables encode hardware mux topology; `test_div_table`/`post_div_table` define non-linear divider encodings; `share_count_*` back `imx_clk_hw_gate2_shared2()` for clocks where one register bit is shared by multiple logical clocks; `hws`/`clk_hw_data` hold the exported onecell provider.
- Dependencies: relies on `dt-bindings/clock/imx7d-clock.h` IDs, the local `clk.h` helper layer (`imx_clk_hw_mux*`, `imx_clk_hw_pllv3`, `imx_clk_hw_pfd`, `imx_clk_hw_gate*`, `imx_clk_hw_cpu`), and two DT nodes: `"fsl,imx7d-anatop"` and `"fsl,imx7d-ccm"`.
- Integration role: maps ANATOP first for PLL/PFD setup, then CCM for root/peripheral clocks, exports the provider with `of_clk_add_hw_provider()`, creates the CPU clock `IMX7D_CLK_ARM`, applies a few default parents (`PLL_*_BYPASS`, `MIPI_CSI`, `GPT1`), and finally registers UART clock aliases.
- Risks and study notes: this is a large hand-coded register map with string-based parent linkage, so typos or wrong offsets are the main maintenance risk; several failures only trigger `WARN_ON()` without unwind; some clocks are marked critical and some shared gates couple unrelated consumers; the file is easiest to read in phases: fixed inputs -> PLLs/PFDs -> root mux/cg/pre/post-div -> CCGR leaf gates.
