# Research: sources/bpf-next/drivers/clk/imx/clk-imx6sll.c

Source group: `group-001103-3f158d7378c1`
Grouped report: `Docs/researches/groups/group-001103-3f158d7378c1_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx6sll.c`
- Purpose: CCM/anatop clock bring-up for i.MX6SLL, covering PLL/PFD registration, mux/divider/gate graph construction, shared audio/SSI clocks, and boot-time reparenting to reach target bus rates.
- Important symbols/config: direct bypass clearing with `CCM_ANALOG_PLL_BYPASS` and `xPLL_CLR()` before clock registration; parent tables for AXI/periph/LDB/LCDIF/EPDC/SSI/SPDIF; `share_count_audio` and `share_count_ssi*`; single init entrypoint `imx6sll_clocks_init()` registered with `CLK_OF_DECLARE_DRIVER`.
- Dependencies: common clock framework, OF/iomap, DT bindings `imx6sll-clock.h`, local IMX helpers like `imx_get_clk_hw_by_name()`, `imx_mmdc_mask_handshake()`, and the `imx_clk_hw_*` constructor family.
- Integration role: exports the 6SLL clock provider and applies platform defaults, especially the periph-source switch used to move AXI/AHB to the intended operating points.
- Risks: several clock relationships are encoded only through parent-name strings; post-registration parent/rate changes are unchecked; some visible asymmetries deserve validation, especially `ldb_di1_div_sel` using the same register/shift pair as `ldb_di0_div_sel`, and `ldb_di1_sel` living at a different register location than `ldb_di0_sel`.
- Study notes: compare this file to `imx6sx`/`imx6ul`; it follows the same design vocabulary but is smaller and uses direct PLL bypass-bit clearing instead of initial `clk_set_parent()` calls.
