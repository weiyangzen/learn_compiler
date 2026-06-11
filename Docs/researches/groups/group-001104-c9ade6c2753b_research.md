## `sources/bpf-next/drivers/clk/imx/clk-imx7d.c`
- Purpose: early boot clock-tree registration for i.MX7D CCM/ANATOP via `CLK_OF_DECLARE`, building the full common-clock hierarchy from oscillator inputs through PLLs/PFDs, root muxes/dividers, and peripheral gates.
- Important symbols/config: the many `*_sel[]` parent-name tables encode hardware mux topology; `test_div_table`/`post_div_table` define non-linear divider encodings; `share_count_*` back `imx_clk_hw_gate2_shared2()` for clocks where one register bit is shared by multiple logical clocks; `hws`/`clk_hw_data` hold the exported onecell provider.
- Dependencies: relies on `dt-bindings/clock/imx7d-clock.h` IDs, the local `clk.h` helper layer (`imx_clk_hw_mux*`, `imx_clk_hw_pllv3`, `imx_clk_hw_pfd`, `imx_clk_hw_gate*`, `imx_clk_hw_cpu`), and two DT nodes: `"fsl,imx7d-anatop"` and `"fsl,imx7d-ccm"`.
- Integration role: maps ANATOP first for PLL/PFD setup, then CCM for root/peripheral clocks, exports the provider with `of_clk_add_hw_provider()`, creates the CPU clock `IMX7D_CLK_ARM`, applies a few default parents (`PLL_*_BYPASS`, `MIPI_CSI`, `GPT1`), and finally registers UART clock aliases.
- Risks and study notes: this is a large hand-coded register map with string-based parent linkage, so typos or wrong offsets are the main maintenance risk; several failures only trigger `WARN_ON()` without unwind; some clocks are marked critical and some shared gates couple unrelated consumers; the file is easiest to read in phases: fixed inputs -> PLLs/PFDs -> root mux/cg/pre/post-div -> CCGR leaf gates.

## `sources/bpf-next/drivers/clk/imx/clk-imx7ulp.c`
- Purpose: split i.MX7ULP clock registration across multiple hardware blocks, with separate `CLK_OF_DECLARE` initializers for `SCG1`, `PCC2`, `PCC3`, and `SMC1`.
- Important symbols/config: `ulp_div_table` is reused by several divider/gate clocks; `pll_pre_sels`, `scs_sels`, `periph_bus_sels`, and `periph_plat_sels` define the SCG and PCC mux choices; `imx7ulp_clk_hw_composite()` is the main helper for PCC peripheral clocks; `IMX7ULP_CLK_ARM` in `SMC1` is just a mux between `"core"` and `"hsrun_core"`.
- Dependencies: uses `dt-bindings/clock/imx7ulp-clock.h`, the `clk.h` helper layer, and per-block DT compatibles (`"fsl,imx7ulp-scg1"`, `"fsl,imx7ulp-pcc2"`, `"fsl,imx7ulp-pcc3"`, `"fsl,imx7ulp-smc1"`).
- Integration role: `SCG1` supplies the primary oscillators/PLLs/PFDs/core-DDR-NIC clocks; `PCC2` and `PCC3` hang peripheral gates/composites off those sources; `SMC1` chooses the active ARM clock path; each block exports its own onecell provider, and PCC2/PCC3 also call `imx_register_uart_clocks()`.
- Risks and study notes: the design is distributed, so consumers depend on multiple providers being present and named consistently; error handling is minimal and mostly warns; several clocks are critical or read-only by construction; `MMDC` is registered with raw `clk_hw_register_gate()`, unlike most other clocks, which is worth noting when comparing lifetime/registration style.

## `sources/bpf-next/drivers/clk/imx/clk-imx8-acm.c`
- Purpose: platform-driver clock mux provider for i.MX8 audio clock mux hardware (ACM) on QM/QXP/DXL variants, focused on audio-routing selectors rather than full PLL/root-tree setup.
- Important symbols/config: `struct clk_imx8_acm_sel` describes each mux; `struct imx8_acm_soc_data` supplies SoC-specific selector tables and mutable `mclk_sels`; `imx8qm_sels`, `imx8qxp_sels`, and `imx8dxl_sels` enumerate the exported mux clocks; runtime PM save/restore stores raw selector registers in `priv->regs[]`.
- Dependencies: uses `dt-bindings/clock/imx8-clock.h`, parent lookup via `struct clk_parent_data`, `pm_runtime`, power-domain APIs, and `devm_clk_hw_register_mux_parent_data_table()`.
- Integration role: `imx8_acm_clk_probe()` maps the block, optionally attaches multiple power domains, runtime-resumes the device, registers mux clocks, patches the SoC `mclk_sels` entries so later muxes can use the newly-created `acm_aud_clk0_sel`/`acm_aud_clk1_sel` as parents, then exports a onecell provider.
- Risks and study notes: the mutable SoC-global `mclk_sels` arrays are updated at probe time, so multiple instances of the same compatible would share that state; `pm_runtime_get_sync()` return value is ignored; register save/restore is blind and will overwrite any out-of-band changes; variant differences are concentrated in parent lists, so compare the `*_aud_clk_sels` and `*_mclk_sels` arrays first.

## `sources/bpf-next/drivers/clk/imx/clk-imx8dxl-rsrc.c`
- Purpose: data-only resource table for the SCU-backed i.MX8DXL clock layer.
- Important symbols/config: `imx8dxl_clk_scu_rsrc_table[]` lists SCU resource IDs and is explicitly documented as needing ascending sort order; `imx_clk_scu_rsrc_imx8dxl` packages the pointer plus count for other code.
- Dependencies: `dt-bindings/firmware/imx/rsrc.h` supplies the `IMX_SC_R_*` constants; `clk-scu.h` supplies `struct imx_clk_scu_rsrc_table`.
- Integration role: this file does not register clocks itself; it provides the resource inventory another SCU clock driver can iterate to expose per-resource clocks.
- Risks and study notes: correctness depends entirely on manual table contents and ordering, with no visible validation beyond `ARRAY_SIZE`; this is a good anchor file when tracing which DXL resources are intended to participate in SCU clock registration.

## `sources/bpf-next/drivers/clk/imx/clk-imx8mm.c`
- Purpose: full platform clock driver for i.MX8M Mini, covering ANATOP PLL setup, CCM composite roots, and CCGR leaf gates.
- Important symbols/config: the large `imx8mm_*_sels[]` tables define mux parents for virtually every root; `share_count_*` implement shared gate-bit reference counting for SAI/PDM/display/NAND groups; `imx8mm_clocks_probe()` builds `hws[]`; DRAM uses `imx8m_clk_hw_fw_managed_composite*()` because TF-A manages those clocks outside Linux.
- Dependencies: `dt-bindings/clock/imx8mm-clock.h`, `clk.h` helpers (`imx8m_clk_hw_composite*`, PLL14xx helpers, CPU helper), DT nodes `"fsl,imx8mm-anatop"` and `"fsl,imx8mm-ccm"`, plus common-clock framework registration.
- Integration role: creates fixed/ext inputs, PLL ref muxes/bypass/gates, fixed-factor SYS PLL outputs, core and bus roots, IP clocks, CCGR gates, the CPU clock `IMX8MM_CLK_ARM`, exports a single onecell provider, and registers UART clock aliases.
- Risks and study notes: `clk_hw_data` and `hws` are file-global singletons, so the driver assumes one instance; failure paths partly rely on manual `imx_unregister_hw_clocks()` and do not unwind every early allocation/map; several enum IDs intentionally alias the same `clk_hw` for backward compatibility; read the file in layers: ANATOP PLLs -> CCM composites -> CCGR gates.

## `sources/bpf-next/drivers/clk/imx/clk-imx8mn.c`
- Purpose: i.MX8M Nano clock-tree driver, structurally similar to 8MM but with Nano-specific PLL lineup, media/audio roots, and M7-related paths.
- Important symbols/config: `m7_alt_pll_*` and `video_pll_*` replace some 8MM-specific pieces; `share_count_*` cover SAI2/3/5/6/7, display/media, PDM, and NAND shared gates; `imx8mn_clocks_probe()` wires PLLs, composites, CCGR gates, and the CPU clock.
- Dependencies: `dt-bindings/clock/imx8mn-clock.h`, ANATOP compatible `"fsl,imx8mn-anatop"`, platform CCM resource, and the same `clk.h` helper family used by other i.MX8M drivers.
- Integration role: exports the SoC clock provider, registers core/bus/media/audio clocks, models TF-A-managed DRAM clocks with `fw_managed` helpers, and calls `imx_register_uart_clocks()` after provider setup.
- Risks and study notes: same singleton-style globals as 8MM; many mux tables include `"dummy"` placeholders, so unsupported hardware selections remain representable; shared media/display gates at `0x45d0` couple multiple outputs through one reference count; compare against `clk-imx8mm.c` to spot Nano-specific deltas quickly.

## `sources/bpf-next/drivers/clk/imx/clk-imx8mp-audiomix.c`
- Purpose: driver for the i.MX8MP audio block controller, exposing its internal muxes/gates and dedicated SAI PLL as a separate clock provider.
- Important symbols/config: register offsets (`CLKEN0`, `SAI*_MCLK_SEL`, `SAI_PLL_*`); macro-generated selector table `sels[]` via `CLK_GATE`, `CLK_SAIn`, and `CLK_PDM`; `clk_imx8mp_audiomix_priv` stores MMIO base, suspend image, and onecell data; optional reset-controller registration is hidden behind `CONFIG_RESET_CONTROLLER`.
- Dependencies: `dt-bindings/clock/imx8mp-clock.h`, `clk.h`, runtime PM, auxiliary bus helpers, and PLL14xx support via `imx_dev_clk_hw_pll14xx()`.
- Integration role: runtime-enables the block before registering clocks, creates generic mux/gate clocks from `sels[]`, then explicitly builds the `sai_pll_ref_sel -> sai_pll -> sai_pll_bypass -> sai_pll_out -> sai_pll_out_div2` chain, exports the provider, and optionally spawns an auxiliary reset device if `#reset-cells` is present.
- Risks and study notes: the suspend/resume path blindly snapshots and restores all listed registers, so firmware-side updates would be lost; the generic registration loop relies on enum numbering matching CLKEN bank layout; `sai_pll_out_div2` is registered by name but not inserted into `clk_hw_data->hws[]`, which is fine for name-based parenting here but means no direct provider ID is visible in this file.

## `sources/bpf-next/drivers/clk/imx/clk-imx8mp.c`
- Purpose: full i.MX8M Plus top-level clock driver, including PLL programming, CCM composites, CCGR gates, and SoC-specific max-rate constraints.
- Important symbols/config: hundreds of `imx8mp_*_sels[]` tables encode mux parents; `share_count_nand/media/usb/audio` manage shared gate bits; `struct imx8mp_clock_constraints` plus `imx8mp_clock_*_constraints[]` define datasheet-derived rate ceilings; `imx8mp_clocks_apply_constraints()` enforces them with `clk_hw_set_rate_range()`.
- Dependencies: `dt-bindings/clock/imx8mp-clock.h`, `linux/units.h` for `HZ_PER_MHZ`, ANATOP and CCM DT mappings, `clk.h` helpers, and optional DT property `fsl,operating-mode` for `"nominal"` vs `"overdrive"` limits.
- Integration role: registers PLLs/ref muxes/bypass/out gates, fixed SYS PLL derived clocks, core/bus/media/audio/peripheral composites, shared CCGR roots, CPU clock `IMX8MP_CLK_ARM`, then applies common constraints and optional mode-specific constraints before publishing the onecell provider and UART aliases.
- Risks and study notes: this file mixes topology definition with policy enforcement, so mistakes in either the parent tables or constraint tables can be hard to spot; max-rate ranges only help if consumers use the common-clock API; several comments note datasheet typos and manual corrections; unlike 8MM/8MN, SYS_PLL1 and SYS_PLL2 are modelled as programmable PLLs rather than fixed-frequency stand-ins.
