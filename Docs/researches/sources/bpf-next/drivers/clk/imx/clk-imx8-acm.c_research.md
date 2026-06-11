# Research: sources/bpf-next/drivers/clk/imx/clk-imx8-acm.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8-acm.c`
- Purpose: platform-driver clock mux provider for i.MX8 audio clock mux hardware (ACM) on QM/QXP/DXL variants, focused on audio-routing selectors rather than full PLL/root-tree setup.
- Important symbols/config: `struct clk_imx8_acm_sel` describes each mux; `struct imx8_acm_soc_data` supplies SoC-specific selector tables and mutable `mclk_sels`; `imx8qm_sels`, `imx8qxp_sels`, and `imx8dxl_sels` enumerate the exported mux clocks; runtime PM save/restore stores raw selector registers in `priv->regs[]`.
- Dependencies: uses `dt-bindings/clock/imx8-clock.h`, parent lookup via `struct clk_parent_data`, `pm_runtime`, power-domain APIs, and `devm_clk_hw_register_mux_parent_data_table()`.
- Integration role: `imx8_acm_clk_probe()` maps the block, optionally attaches multiple power domains, runtime-resumes the device, registers mux clocks, patches the SoC `mclk_sels` entries so later muxes can use the newly-created `acm_aud_clk0_sel`/`acm_aud_clk1_sel` as parents, then exports a onecell provider.
- Risks and study notes: the mutable SoC-global `mclk_sels` arrays are updated at probe time, so multiple instances of the same compatible would share that state; `pm_runtime_get_sync()` return value is ignored; register save/restore is blind and will overwrite any out-of-band changes; variant differences are concentrated in parent lists, so compare the `*_aud_clk_sels` and `*_mclk_sels` arrays first.
