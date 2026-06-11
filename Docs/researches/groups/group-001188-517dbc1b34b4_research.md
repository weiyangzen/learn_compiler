## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-a31.c`
- Purpose: full CCU description for Allwinner A31/A31s main clock controller, defining PLLs, bus clocks, module clocks, reset lines, and probe-time hardware fixups.
- Important symbols/configuration: many `SUNXI_CCU_*` macro-instantiated clocks; notable special cases are `pll_audio_sdm_table`, `pll_mipi_clk`, custom `ahb1_clk`, `csi*_mclk_clk`, GPU clocks with fixed predivs, `sun6i_a31_hw_clks`, `sun6i_a31_ccu_resets`, and `sun6i_a31_cpu_nb`.
- Dependencies: Linux common clock framework plus sunxi-ng helpers from `ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mux.h`, `ccu_nm.h`, `ccu_nkm.h`, `ccu_phase.h`, `ccu_sdm.h`; clock/reset IDs come from `ccu-sun6i-a31.h`.
- Integration role: registers all clocks/resets through `devm_sunxi_ccu_probe()`, exposes DT-compatible `allwinner,sun6i-a31-ccu`, and uses a mux notifier so CPU clock is temporarily switched to the 24 MHz oscillator during PLL changes.
- Risks: probe forcibly rewrites PLL Audio divider, PLL MIPI mode, and AHB1 source/divider; comments explicitly note unsupported HDMI-mode MIPI behavior and unsupported EMAC module clock; several fixed-factor audio aliases do not match intuitive names because the 1x divider is hardwired.
- Study notes: the file is mostly declarative data for register layout; the real behavior hinges on parent lists, mux tables, divider tables, and the `clk_hw_onecell_data`/reset map inventories that define the exported ABI.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-a31.h`
- Purpose: local clock ID header tying this CCU driver to DT binding clock/reset numbers.
- Important symbols/configuration: numeric `CLK_*` indices for `sun6i_a31_hw_clks`, with comments marking clocks exported directly by bindings versus internal-only slots; `CLK_NUMBER` derives from `CLK_OUT_C + 1`.
- Dependencies: includes DT binding headers `sun6i-a31-ccu.h` and reset bindings.
- Integration role: keeps the `.hws[]` array layout in `ccu-sun6i-a31.c` aligned with external consumers.
- Risks: gaps and “exported” comment markers mean index stability matters; wrong ordering would silently corrupt the clock provider ABI.
- Study notes: comments are part of the contract, especially around omitted/internal clocks like generated 2x outputs or unimplemented EMAC.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-rtc.c`
- Purpose: RTC-domain CCU support for newer sun6i-style RTC blocks used on H616, R329, and A523, including internal oscillator handling and 32 kHz fanout selection.
- Important symbols/configuration: `sun6i_rtc_match_data` drives per-SoC behavior; custom `ccu_iosc_ops` and `ccu_iosc_32k_ops` implement calibrated/non-calibrated internal oscillator logic; `osc32k_clk`, `rtc_32k_clk`, and `osc32k_fanout_clk` are muxes whose parent counts are patched at probe time.
- Dependencies: Linux clock/of APIs, sunxi-ng common clock helpers, and `ccu-sun6i-rtc.h`.
- Integration role: `sun6i_rtc_ccu_probe()` is a helper, not a standalone platform driver here; it conditionally links external 32 kHz input, mutates registration data based on the matched compatible, then calls `devm_sunxi_ccu_probe()`.
- Risks: global `have_iosc_calibration` affects clock ops behavior process-wide for this compilation unit; registration data structures are mutated at probe time, so correctness depends on one-time initialization assumptions; missing external oscillator turns `ext-osc32k-gate` into an unregistered orphan.
- Study notes: this file mixes declarative CCU descriptions with real clock-op logic, unlike most SoC CCU files; the calibration path derives rates from raw RTC calibration register contents.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-rtc.h`
- Purpose: local ID definitions for RTC CCU clocks layered on top of DT binding IDs.
- Important symbols/configuration: defines only local additions/offsets such as `CLK_IOSC_32K`, `CLK_EXT_OSC32K_GATE`, `CLK_OSC24M_32K`, `CLK_RTC_32K`; `CLK_NUMBER` ends at `CLK_RTC_32K + 1`.
- Dependencies: includes `dt-bindings/clock/sun6i-rtc.h`.
- Integration role: indexes the `sun6i_rtc_ccu_hw_clks.hws[]` table.
- Risks: compact numbering means any mismatch with binding-defined earlier IDs breaks provider consumers.
- Study notes: the small header reflects that some IDs come directly from the binding include rather than being redeclared locally.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a23-a33.h`
- Purpose: shared clock ID header for both A23 and A33 CCU drivers.
- Important symbols/configuration: defines common `CLK_*` indices plus comments documenting exported clocks and internal gaps; `CLK_NUMBER` is `CLK_ATS + 1`.
- Dependencies: A23/A33 DT clock/reset binding headers.
- Integration role: both `ccu-sun8i-a23.c` and `ccu-sun8i-a33.c` build their onecell clock tables against this numbering.
- Risks: sharing one numbering scheme across two related but non-identical drivers requires careful slot compatibility.
- Study notes: comments highlight where a clock exists conceptually but is exported via binding-generated numbering rather than a local define.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a23.c`
- Purpose: CCU driver for Allwinner A23, defining its PLLs, bus gates, module clocks, resets, and probe-time PLL fixups.
- Important symbols/configuration: `pll_cpux_clk` as explicit `struct ccu_nkmp`, audio SDM table, hardwired `pll_mipi_clk`, bus gates named `bus_*`, and `sun8i_a23_hw_clks`/`sun8i_a23_ccu_resets`.
- Dependencies: sunxi-ng CCU helpers across divider/gate/mux/phase/SDM layers and the shared A23/A33 header.
- Integration role: `sun8i_a23_ccu_probe()` maps registers, forces Audio-1x divider and MIPI mode, then registers the descriptor via `devm_sunxi_ccu_probe()` for compatible `allwinner,sun8i-a23-ccu`.
- Risks: comments note unknown USB parentage and unsupported HDMI-mode MIPI behavior; audio naming mismatch from forced divider still applies; no notifier protection around CPU PLL changes here, unlike some later SoCs.
- Study notes: relative to A33, this file is the simpler baseline; many clocks are built with macros, while a few custom structs reveal where hardware encoding needed manual description.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a33.c`
- Purpose: CCU driver for Allwinner A33, closely related to A23 but with extra DDR/audio details and CPU PLL/mux notifiers.
- Important symbols/configuration: adds `pll_ddr1_clk`, `pll_ddr_clk` mux, `dram_clk`, `ac_dig_4x_clk`, `bus_sat_clk`, `sun8i_a33_pll_cpu_nb`, and `sun8i_a33_cpu_nb`; fixed-factor audio outputs and onecell/reset tables are adapted to shared IDs.
- Dependencies: same sunxi-ng helper family as A23, minus SDM helper include differences, plus shared header.
- Integration role: probe performs the same Audio/MIPI coercion as A23, then registers the CCU and installs notifier hooks to gate/ungate CPU PLL and reparent CPU during rate changes.
- Risks: probe mutates live PLL settings; DDR clocking is more complex due to dual DDR PLL sources; shared numbering with A23 means omissions/additions must remain ABI-compatible.
- Study notes: compare against A23 to isolate SoC deltas; the notifier setup is the main operational difference beyond the extra clocks.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a83t.c`
- Purpose: CCU driver for A83T, covering dual CPU-cluster PLLs, a larger multimedia clock tree, and lock-register based PLL handling.
- Important symbols/configuration: `CCU_SUN8I_A83T_LOCK_REG`, separate `pll_c0cpux_clk`/`pll_c1cpux_clk`, custom `pll_audio_clk` with fixed post-div and SDM, `ahb2_clk`, `cci400_clk`, `sun8i_a83t_cpu_pll_fixup()`, and large clock/reset inventories.
- Dependencies: clock framework, sunxi-ng CCU helpers, and `ccu-sun8i-a83t.h`.
- Integration role: probe enforces audio d1/d2 settings and clears CPU PLL P-dividers before registering the CCU for `allwinner,sun8i-a83t-ccu`.
- Risks: several comments describe intentional model simplifications versus hardware reality; `sun8i_a83t_cpu_pll_fixup()` may overwrite existing PLL multiplier choices when P was set; no MIPI HDMI-mode support.
- Study notes: this file uses more handwritten `struct ccu_*` objects because the hardware diverges from simple macro templates; the lock register indirection is a key architectural difference from earlier SoCs.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a83t.h`
- Purpose: local clock ID definitions for A83T CCU export ordering.
- Important symbols/configuration: IDs for dual CPU PLLs/clocks, `CLK_CCI400`, `CLK_DRAM`, `CLK_MBUS`, and `CLK_NUMBER` as `CLK_GPU_HYD + 1`.
- Dependencies: A83T DT clock/reset binding headers.
- Integration role: matches the `sun8i_a83t_hw_clks` array and external consumers.
- Risks: comments indicate some clocks are exported through other blocks, so index gaps are intentional and must remain stable.
- Study notes: unlike earlier headers, this one reflects a bigger multimedia/dual-cluster topology.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-de2.c`
- Purpose: shared CCU driver for display-engine sub-blocks (DE2/DE3/DE33 variants), not the main SoC CCU.
- Important symbols/configuration: bus gates and module gates for mixers/writeback/rotator; paired divider definitions for generic SoCs (`de`) and A83T-specific parentage (`pll-de`); multiple `clk_hw_onecell_data`/reset maps and `sunxi_ccu_desc` variants selected by compatible string.
- Dependencies: Linux clock/reset APIs, sunxi-ng CCU helpers, and `ccu-sun8i-de2.h`.
- Integration role: `sunxi_de2_clk_probe()` enables parent bus/mod clocks, deasserts reset, performs DE33-specific register writes for H616, then registers the appropriate clock/reset descriptor from DT match data.
- Risks: correctness depends on external bus/mod clocks and reset controller being available; DE33 magic writes at `0x24`/`0x28` are unexplained except by comment; some reset maps intentionally omit shared reset lines.
- Study notes: this is a good example of one driver serving multiple hardware cuts by swapping only the exported clock table and reset map.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-de2.h`
- Purpose: ID header for DE2-family sub-CCU clocks.
- Important symbols/configuration: intermediary divider IDs `CLK_MIXER0_DIV` etc. are explicitly “not exported”; separate count macros for variants with and without rotator support.
- Dependencies: `sun8i-de2` clock/reset DT bindings.
- Integration role: lets each variant’s `clk_hw_onecell_data.num` match the hardware block shape.
- Risks: the same clock names exist across variants with different exported set sizes; using the wrong count macro would expose nonexistent clocks.
- Study notes: very small header, but it encodes the variant split central to `ccu-sun8i-de2.c`.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-h3.c`
- Purpose: CCU driver shared by H3 and H5 main CCUs, with variant-specific DRAM/reset/export differences.
- Important symbols/configuration: two periph PLLs, `ahb2_clk`, broken-H3 `dram` modeled as fixed factor vs H5 muxed DRAM clock, many bus/module clocks, `sun8i_h3_hw_clks` and `sun50i_h5_hw_clks`, plus CPU PLL/mux notifiers.
- Dependencies: broad sunxi-ng helper set including SDM; header `ccu-sun8i-h3.h`; DT match data selects H3 vs H5 descriptor.
- Integration role: probe only forces Audio-1x divider, then registers the matched descriptor and installs CPU PLL/mux notifiers for safe rate changes.
- Risks: H3/H5 share most declarations but diverge in exported clock tables and reset maps; H3 DRAM is intentionally nonprogrammable due to broken hardware; reset maps differ subtly, including H5-specific `SCR1`.
- Study notes: this file is a useful pattern for handling close SoC relatives by reusing almost all clock declarations while swapping onecell/reset descriptors.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-h3.h`
- Purpose: local clock ID definitions for H3/H5 shared CCU code.
- Important symbols/configuration: numbering for PLLs, bus clocks, and module clocks; separate total counts `CLK_NUMBER_H3` and `CLK_NUMBER_H5`.
- Dependencies: H3 DT clock/reset binding headers.
- Integration role: both exported hardware tables in `ccu-sun8i-h3.c` rely on these indices.
- Risks: same driver supports two ABI shapes; choosing the wrong count or mapping would expose missing clocks or truncate valid ones.
- Study notes: comments document which PLL outputs are exported directly and where numbering intentionally skips internal/generated clocks.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r.c`
- Purpose: PRCM/R-CCU driver for the always-on “R” domain used on A83T/H3/A64 family parts.
- Important symbols/configuration: `ar100_clk` with variable predivider, fixed-factor `ahb0_clk`, `apb0_clk`, reusable `apb0_gate_parent`, generic `ir_clk`, and A83T-specific `a83t_ir_clk` with different parents/prediv.
- Dependencies: sunxi-ng divider/gate/mp/nm/reset helpers and `ccu-sun8i-r.h`.
- Integration role: selects a descriptor by compatible string and registers a small set of always-on peripheral clocks/resets through `devm_sunxi_ccu_probe()`.
- Risks: file mutability assumptions are visible in comments about non-const parent arrays for A83T; variant-specific exported sets differ, so the same declarations are selectively exposed.
- Study notes: much smaller than the main CCUs; focus on the separation between internal bus clocks (`AHB0/APB0`) and exported leaf clocks.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r.h`
- Purpose: local ID header for R-domain CCU exports.
- Important symbols/configuration: `CLK_AHB0` and `CLK_APB0` are marked as not exported by bindings but still assigned local indices; `CLK_NUMBER` ends at `CLK_IR + 1`.
- Dependencies: `sun8i-r-ccu` clock/reset DT bindings.
- Integration role: aligns the onecell clock arrays in `ccu-sun8i-r.c`.
- Risks: small numbering space means any off-by-one directly breaks consumers.
- Study notes: the comments matter because some clocks exist only as provider internals while others are binding-visible.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r40.c`
- Purpose: large CCU driver for R40, including main PLLs, SATA-related clocks, many bus/module clocks, resets, probe-time policy writes, and a restricted regmap for GMAC.
- Important symbols/configuration: `pll_periph0_sata_clk`, `pll_sata_clk`/`pll_sata_out_clk`, forced MIPI mode and OHCI parent selection, `osc12M_clk`, extensive bus/module inventories, `sun8i_r40_ccu_regmap_config`, and `SUN8I_R40_SYS_32K_CLK_REG` key write.
- Dependencies: sunxi-ng helpers, Linux regmap, and `ccu-sun8i-r40.h`.
- Integration role: probe does several hardware coercions, publishes a restricted regmap so the GMAC driver can touch only `SUN8I_R40_GMAC_CFG_REG`, registers the CCU, and installs CPU PLL/mux notifiers.
- Risks: many comments flag unsupported hardware constraints in PLL formulas; probe writes policy values into USB clocking and SYS-32K source selection; exported regmap intentionally hides all but one register, so dependent drivers must fit that contract.
- Study notes: this is one of the more operationally complex CCU files because it mixes clock provider setup with cross-driver register sharing and board-policy-like defaults.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r40.h`
- Purpose: local clock ID header for the R40 CCU provider.
- Important symbols/configuration: IDs include derived fixed-factor outputs like `CLK_OSC_12M`, multiple periph/video 2x outputs, SATA-specific clocks, and `CLK_NUMBER` as `CLK_OUTB + 1`.
- Dependencies: R40 DT clock/reset binding headers.
- Integration role: used by `sun8i_r40_hw_clks` to expose the large R40 clock namespace consistently.
- Risks: many generated clocks are interleaved with primary PLLs; keeping these indices stable is critical because the provider exports a broad ABI surface.
- Study notes: the header’s comments are useful to distinguish exported root clocks from internal or derived helpers that still occupy ABI slots.
