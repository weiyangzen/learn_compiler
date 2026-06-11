## `sources/bpf-next/drivers/clk/renesas/r8a774a1-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR description for RZ/G2M (`r8a774a1`), mapping DT-visible core clocks plus module-stop clocks into the Renesas common clock framework.
- Key symbols/config: `r8a774a1_core_clks[]` builds the clock tree from `extal/extalr` through `PLL0-4`, `s0-s3`, SD/RPC clocks, and div6 clocks like `canfd`, `csi0`, `mso`, `hdmi`. `r8a774a1_mod_clks[]` assigns module IDs to parent clocks. `CPG_PLL_CONFIG_INDEX(md)` decodes mode pins 14/13/19/17 into `cpg_pll_configs[16]`.
- Dependencies: relies on `dt-bindings/clock/r8a774a1-cpg-mssr.h`, `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, and `rcar_rst_read_mode_pins()` from the reset block.
- Integration role: `r8a774a1_cpg_mssr_init()` validates the mode-pin combination, rejects prohibited entries via `extal_div == 0`, then calls `rcar_gen3_cpg_init(..., CLK_EXTALR, cpg_mode)`. `r8a774a1_cpg_mssr_info` exports arrays, critical clocks (`RWDT`, `INTC-AP`), and `rcar_gen3_cpg_clk_register`.
- Risks/study notes: correctness depends on exact parent/divider tables and module IDs matching hardware manuals/DT bindings; the prohibited-setting guard prevents silent overclocking. This file is a good baseline for “full” Gen3 SoCs with PLL0/1/2/3/4 and both SD/RPC programmable clocks.

## `sources/bpf-next/drivers/clk/renesas/r8a774b1-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR data for `r8a774b1`, very close to `r8a774a1` but modeling a slightly different SoC block inventory.
- Key symbols/config: `r8a774b1_core_clks[]` omits `PLL2` and `Z2` from the internal/DT-exported tree compared with `r8a774a1`; `r8a774b1_mod_clks[]` differs materially in module inventory, e.g. includes `tpu0`, `du3`, `sata0`, and lacks some `a1` blocks.
- Dependencies: same Gen3 stack as other R-Car Gen3 parts, with clock IDs from `r8a774b1-cpg-mssr.h`.
- Integration role: identical init pattern to other mode-pin-driven Gen3 files: read reset mode pins, map to `cpg_pll_configs`, reject prohibited settings, then register via `rcar_gen3_cpg_init`.
- Risks/study notes: easy copy/paste hazard because the topology is nearly identical to `a1/e1/7795/7796`; review module IDs and exported DT clock enums first when comparing variants.

## `sources/bpf-next/drivers/clk/renesas/r8a774c0-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a774c0`, using the “E3/D3-style” PLL0-derived topology rather than the broader `PLL0-4` layout.
- Key symbols/config: core tree uses fixed-ratio synthetic clocks (`PLL0D4/D6/D8/D20/D24`, `PLL1D2`, `PE`, `OCO`) and special macros such as `DEF_FIXED_RPCSRC_E3`, `DEF_GEN3_PE`, `DEF_GEN3_RCKSEL`, `DEF_DIV6_RO`. Mode-pin decode uses only `MD19` with a 2-entry `cpg_pll_configs[]`.
- Dependencies: Gen3 CPG helpers plus `CPG_RCKCR`-backed divider/read-only clock support from the common headers.
- Integration role: `r8a774c0_cpg_mssr_init()` is simpler than many Gen3 files because there is no prohibited-setting table entry; it directly selects between two PLL3 ratios and calls `rcar_gen3_cpg_init(..., 0, cpg_mode)`.
- Risks/study notes: this file is the clearest example of the alternate Gen3 family where `r` can switch between `RINT` and `OCO`, and where “PE” companion clocks (`s0d6c`, `s3d1c`, etc.) feed modules. Study this when tracing E3/D3 clocking features rather than classic R-Car H3/M3 style trees.

## `sources/bpf-next/drivers/clk/renesas/r8a774e1-cpg-mssr.c`
- Purpose: Gen3 clock description for `r8a774e1`, structurally close to H3/M3-class parts but with a larger multimedia module list.
- Key symbols/config: full `PLL0-4` topology, exported clocks include `z/z2/zg`, `cr`, SD/RPC/HDMI/CANFD dividers. `r8a774e1_mod_clks[]` adds more display/video modules (`vcplf`, `vdpb`, `vspbc`, `vspbd`, `vspi1`, extra FCP blocks) than the leaner `a1/b1` variants.
- Dependencies: same Gen3 framework and DT binding model as neighboring files.
- Integration role: standard Gen3 init path with prohibited mode-pin rejection and `CLK_EXTALR` as the alternate R clock source.
- Risks/study notes: the dense video/FCP/VSP block list makes module-ID mismatches more likely than in smaller variants. Good comparison target for high-end Gen3 SoCs versus trimmed SKUs.

## `sources/bpf-next/drivers/clk/renesas/r8a7790-cpg-mssr.c`
- Purpose: Gen2 CPG/MSSR definition for `r8a7790`, exposing a different clock model and using Gen2 registration/init hooks.
- Key symbols/config: `r8a7790_core_clks[]` uses Gen2 clock types (`CLK_TYPE_GEN2_*`) for derived clocks like `z`, `lb`, `adsp`, `sdh`, `sd0`, `sd1`, `qspi`, `rcan`, plus fixed-rate outputs and `DIV6P1` clocks. `cpg_pll_configs[8]` is indexed from mode pins 14/13/19 and passed to `rcar_gen2_cpg_init(..., 2, cpg_mode)`.
- Dependencies: `rcar-gen2-cpg.h` instead of Gen3/Gen4, DT IDs from `r8a7790-cpg-mssr.h`, reset mode-pin API.
- Integration role: `r8a7790_cpg_mssr_info` binds the Gen2 arrays, critical clocks (`RWDT`, `INTC-SYS`), and `rcar_gen2_cpg_clk_register`.
- Risks/study notes: note the Gen2-specific meaning of PLL tables and the comment that manual values refer to VCO outputs. This file is useful to contrast older Gen2 naming (`irqc`, `intc-sys`, `usb3.0`) and clock-generation conventions against later Gen3 files.

## `sources/bpf-next/drivers/clk/renesas/r8a7791-cpg-mssr.c`
- Purpose: Gen2 CPG/MSSR for `r8a7791`, with runtime fixup support for `r8a7793` compatibility.
- Key symbols/config: `r8a7791_core_clks[]` is `__initdata` and mutable; init scans the array and changes `R8A7791_CLK_ZG` divider from 3 to 5 when `of_device_is_compatible(..., "renesas,r8a7793-cpg-mssr")`. Module list extends serial coverage (`scifa3-5`) and some GPIOs beyond the base `7791` subset.
- Dependencies: adds `<linux/of.h>` for compatibility probing; otherwise same Gen2 infrastructure as `r8a7790`.
- Integration role: standard mode-pin decode into `cpg_pll_configs`, plus one-time DT-compatible-specific clock-tree mutation before `rcar_gen2_cpg_init`.
- Risks/study notes: mutating a global core clock array in init is subtle; it works because the array is non-const `__initdata`, but it makes this file variant-sensitive in a way most others are not. This is the main study point.

## `sources/bpf-next/drivers/clk/renesas/r8a7792-cpg-mssr.c`
- Purpose: Gen2 clock description for `r8a7792`, a smaller SoC with fewer external inputs and a distinct PLL0 ratio model.
- Key symbols/config: only `extal` input, no `usb_extal`; core clocks are mostly fixed dividers with `qspi`, `sd`, `rcan`, `osc`, `r`. `cpg_pll_configs[]` has four fields per entry, carrying an extra PLL0 multiplier term compared with `7790/7791`.
- Dependencies: Gen2 CPG helpers and `r8a7792` DT binding IDs.
- Integration role: `r8a7792_cpg_mssr_init()` selects the PLL config and passes a divider argument of `3` to `rcar_gen2_cpg_init`, reflecting the documented PLL0 VCO/3 behavior.
- Risks/study notes: the comments explicitly distinguish PLL0 and PLL1 divisor semantics; this file is a compact example where reading the PLL table comments is necessary to understand why init uses `3` instead of `2`.

## `sources/bpf-next/drivers/clk/renesas/r8a7794-cpg-mssr.c`
- Purpose: Gen2 CPG/MSSR for `r8a7794`, another trimmed SoC with a reduced PLL-config table and smaller module inventory.
- Key symbols/config: like `r8a7792`, it uses fixed-divider outputs and a short module list, but the PLL table only depends on mode pins 14 and 13 because the documented configurations all assume `MD19 = 1`.
- Dependencies: standard Gen2 clock/reset headers with `r8a7794` binding IDs.
- Integration role: `CPG_PLL_CONFIG_INDEX(md)` ignores `MD19`; init calls `rcar_gen2_cpg_init(..., 3, cpg_mode)` and publishes critical `RWDT`/`INTC-SYS`.
- Risks/study notes: because the mode-pin decode intentionally drops one bit, this file is easy to misread if you expect the 3-bit Gen2 pattern used by `7790/7791/7792`. The reduced module list also means gaps are intentional, not omissions.

## `sources/bpf-next/drivers/clk/renesas/r8a7795-cpg-mssr.c`
- Purpose: flagship Gen3 CPG/MSSR for `r8a7795` (H3 family), serving as a template for many later Gen3 SoC files.
- Key symbols/config: full `PLL0-4` clock tree, rich module list spanning display, video, DRIF, USB, CSI, HDMI, IMR, audio, and storage. `r8a7795_denylist[]` blacklists `r8a7795` `ES1.*` revisions via `soc_device_match()`.
- Dependencies: adds `<linux/sys_soc.h>` for revision filtering; otherwise standard Gen3 clock/reset stack.
- Integration role: init first panics on denylisted revisions, then performs the usual mode-pin decode and prohibited-setting rejection before calling `rcar_gen3_cpg_init`.
- Risks/study notes: the deliberate `panic()` is unusual for clock drivers and exists to prevent unsupported silicon from booting with potentially unsafe clocks. This file is the most important Gen3 reference implementation in the set.

## `sources/bpf-next/drivers/clk/renesas/r8a7796-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a7796` (M3-W/W+), derived from `r8a7795` with per-compatible module fixups.
- Key symbols/config: near-clone of the H3-style tree, but `r8a7796_mod_clks[]` is mutable `__initdata`. `r8a77961_mod_nullify[]` lists `MOD_CLK_ID(617)` (`FCPCI0`) for removal on `renesas,r8a77961-cpg-mssr`.
- Dependencies: adds `<linux/of.h>` and uses `mssr_mod_nullify()` from the common MSSR layer.
- Integration role: after normal mode-pin validation, init conditionally nullifies unsupported module clocks for the `r8a77961` compatible, then calls `rcar_gen3_cpg_init`.
- Risks/study notes: this is another variant-mutation file; the important pattern is adjusting the module-stop table, not the core clock tree. Compare with `r8a7791`, which mutates the core clock dividers instead.

## `sources/bpf-next/drivers/clk/renesas/r8a77965-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a77965`, a feature-reduced derivative of the `7796/7795` family.
- Key symbols/config: same overall H3/M3-style `PLL0/1/3/4` structure, but no `PLL2`/`Z2`; module inventory is trimmed and includes a `dab` clocked block. `cpg_pll_configs[]` and init logic match the common 16-entry Gen3 table.
- Dependencies: plain Gen3 clock framework and DT binding IDs.
- Integration role: standard `rcar_rst_read_mode_pins` -> reject prohibited setting -> `rcar_gen3_cpg_init(CLK_EXTALR, ...)` flow, with no runtime fixups.
- Risks/study notes: because it is close to `r8a774b1` and `r8a7796`, careful diffing of module IDs and DT-visible clocks matters more than the common init path.

## `sources/bpf-next/drivers/clk/renesas/r8a77970-cpg-mssr.c`
- Purpose: Gen3-like CPG/MSSR for `r8a77970`, with custom SD clock registration instead of the stock `DEF_GEN3_SDH/SD` helpers.
- Key symbols/config: introduces SoC-specific clock types `CLK_TYPE_R8A77970_SD0H` and `CLK_TYPE_R8A77970_SD0`, plus `cpg_sd0h_div_table[]` and `cpg_sd0_div_table[]`. `r8a77970_cpg_clk_register()` intercepts those types and calls `clk_register_divider_table()` on `CPG_SD0CKCR`.
- Dependencies: adds `<linux/clk-provider.h>` and `rcar-cpg-lib.h` for custom divider registration; still uses Gen3 init code and common `cpg_lock`.
- Integration role: `r8a77970_cpg_mssr_info` replaces the normal `cpg_clk_register` callback with `r8a77970_cpg_clk_register`, while init remains a straightforward mode-pin decode and `rcar_gen3_cpg_init`.
- Risks/study notes: this is the main file in the set where clock registration behavior is customized per-clock type. The divider tables and bit shifts (`8` for `sd0h`, `4` for `sd0`) are the critical hardware-facing details.

## `sources/bpf-next/drivers/clk/renesas/r8a77980-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a77980`, using a smaller clock tree with an OCO-backed selectable `r` clock.
- Key symbols/config: no `PLL0` in the visible core clock enum; core outputs are mostly fixed `s0/s1/s2/s3` derivatives plus a single SD channel, `RPC`, and `DEF_GEN3_MDSEL("r", ..., 29, CLK_EXTALR, ..., CLK_OCO, ...)`. PLL configs depend only on mode pins 14/13.
- Dependencies: standard Gen3 framework plus `<linux/sys_soc.h>` included but not used in visible code.
- Integration role: init directly selects a 4-entry PLL config and calls `rcar_gen3_cpg_init`; there is no prohibited-setting check in this file.
- Risks/study notes: the selectable `r` clock and reduced SD/PCIe/IMP-centric module set make this a good example of a narrower automotive/vision SoC clock map.

## `sources/bpf-next/drivers/clk/renesas/r8a77990-cpg-mssr.c`
- Purpose: Gen3 E3-style CPG/MSSR for `r8a77990`, closely related to `r8a774c0`.
- Key symbols/config: fixed synthetic `PLL0` at `x100`, derived `PLL0D*` clocks, `PE`-based companion clocks, read-only `RINT/OCO` handling, and `DEF_FIXED_RPCSRC_E3`. Mode-pin selection depends only on `MD19`.
- Dependencies: Gen3 CPG helpers and `r8a77990` DT binding constants.
- Integration role: init is minimal: choose one of two PLL3 ratios, call `rcar_gen3_cpg_init(..., 0, cpg_mode)`, and publish the clock/module arrays.
- Risks/study notes: compare against `r8a774c0` to understand what changes are true SoC differences versus the shared E3-family clock architecture; modules differ more than the init logic.

## `sources/bpf-next/drivers/clk/renesas/r8a77995-cpg-mssr.c`
- Purpose: compact Gen3/D3-style CPG/MSSR for `r8a77995`, with unusual fixed-ratio PLL0 derivation.
- Key symbols/config: `PLL0` is modeled as `4/250` relative to `CLK_MAIN`, then split into `PLL0D2/D3/D5`; `PE` and `RCKSEL` helpers are used similarly to `r8a77990`, but the tree is smaller and SD/eMMC coverage is limited to one channel. `LAST_DT_CORE_CLK` is `CPEX`.
- Dependencies: standard Gen3 framework and `r8a77995` binding IDs.
- Integration role: 2-entry `cpg_pll_configs[]` keyed by `MD19`; init selects config and calls `rcar_gen3_cpg_init(..., 0, cpg_mode)`.
- Risks/study notes: the non-intuitive `DEF_FIXED(".pll0", ..., 4, 250)` is the standout detail; tracing downstream frequencies requires paying attention to that inverted-looking ratio.

## `sources/bpf-next/drivers/clk/renesas/r8a779a0-cpg-mssr.c`
- Purpose: first Gen4 file in the set, defining the much larger and more parameterized CPG/MSSR for `r8a779a0`.
- Key symbols/config: introduces `DEF_PLL` for `CLK_TYPE_GEN4_PLL2X_3X`, explicit PLL control-register offsets (`CPG_PLL20CR` etc.), Gen4 `Z`/`SD`/`RPC`/`OSC`/`MDSEL` macros, and a significantly larger module space (`num_hw_mod_clks = 15 * 32`). `reg_layout = CLK_REG_LAYOUT_RCAR_GEN4` selects a different register model.
- Dependencies: uses `rcar-gen4-cpg.h` instead of Gen2/Gen3, plus clock-provider headers required by the Gen4 layer.
- Integration role: init decodes only mode pins 14/13 into `rcar_gen4_cpg_pll_config`, then calls `rcar_gen4_cpg_init`. `r8a779a0_cpg_mssr_info` wires the Gen4 register callback and layout.
- Risks/study notes: this file marks a structural shift from prior generations: more synthesized source clocks, per-domain outputs (`VIP`, `VCBUS`, `ICU`, `CNNDSP`), and a wider hardware module bitmap. Good starting point for Gen4 study.

## `sources/bpf-next/drivers/clk/renesas/r8a779f0-cpg-mssr.c`
- Purpose: Gen4 CPG/MSSR for `r8a779f0`, focused on domain-specific peripheral clocks rather than the wider multimedia spread seen in `a0/g0/h0`.
- Key symbols/config: uses Gen4 PLL helper variants `DEF_GEN4_PLL_F9_24` / `V9_24`, many domain clocks (`S0D*_MM`, `*_RT`, `*_PER`, `*_HSC`), async peripheral clocks (`SASYNCPER`, `SASYNCRT`), and `SDSRC`/`RPCSRC` modeled as Gen4 base clocks.
- Dependencies: Gen4 framework and register layout; uses `CLK_EXTALR` vs `OCO` selection for `R`.
- Integration role: standard Gen4 init with prohibited-setting rejection, then `rcar_gen4_cpg_init`. `num_hw_mod_clks = 28 * 32` shows a much larger module-stop space than Gen3.
- Risks/study notes: naming encodes clock domains directly; understanding which suffix maps to which subsystem is essential when reading module assignments. This file is a good template for Gen4 “partitioned clock domain” naming.

## `sources/bpf-next/drivers/clk/renesas/r8a779g0-cpg-mssr.c`
- Purpose: Gen4 CPG/MSSR for `r8a779g0`, expanding the domain-specific clocking pattern with separate VIO/VC/HSC/video source clocks.
- Key symbols/config: adds `S0_VIO`, `S0_VC`, `S0_HSC`, `SV_VIP`, `SV_IR`, `VIO`, `VC`, and many domain-qualified outputs such as `S0D*_VIO`, `S0D*_VC`, `S0D*_HSC`, `VIOBUS*`, `VCBUS*`. Uses `DEF_GEN4_PLL_F8_25` / `V8_25`.
- Dependencies: standard Gen4 headers; no explicit critical-clock array is published in `cpg_mssr_info`, unlike most earlier files.
- Integration role: init matches the normal Gen4 mode-pin flow and prohibited-setting guard. The info struct sets `num_hw_mod_clks = 30 * 32` and the Gen4 register layout.
- Risks/study notes: the absence of `.crit_mod_clks` in the exported info is a visible behavioral difference. Study this file for how newer Gen4 SoCs express multiple internal performance domains directly in clock names.

## `sources/bpf-next/drivers/clk/renesas/r8a779h0-cpg-mssr.c`
- Purpose: Gen4 CPG/MSSR for `r8a779h0`, closely related to `r8a779g0` but with more specialized source clocks and different PLL-derived buses.
- Key symbols/config: adds `PLL4_DIV5`, `IMPASRC`, `IMPBSRC`, `VIOSRC`, `VCSRC`, and corresponding outputs like `IMPAD1/4`, `IMPB`, `VIOBUSD1/2`, `VCBUSD1/2`. Uses four `ZC*` clocks instead of a single `Z0`. DT binding include path differs: `renesas,r8a779h0-cpg-mssr.h`.
- Dependencies: same Gen4 framework; the binding header path change is notable because it embeds `renesas,` in the filename.
- Integration role: standard Gen4 init with prohibited-setting rejection and `rcar_gen4_cpg_init`, plus `CLK_REG_LAYOUT_RCAR_GEN4`.
- Risks/study notes: compared with `g0`, clock naming is even more source-centric; the file is best read by grouping clocks into compute, peripheral, VIO, VC, and HSC domains rather than linearly. The module names using `a:b` syntax (`avb0:rgmii0`, `wdt1:wdt0`, `tsc2:tsc1`) are also a visible naming convention change.
