## `sources/bpf-next/drivers/clk/qcom/videocc-sc7280.c`
Purpose: Qualcomm SC7280 VideoCC driver registering one Lucid PLL, two RCG sources, several branch clocks, and two GDSCs for the video block.

- Important symbols: `video_pll0_config` targets 400 MHz PLL programming; `video_cc_iris_clk_src` and `video_cc_sleep_clk_src` are the main programmable sources; `video_cc_sc7280_clocks[]` maps DT binding IDs to `clk_regmap`s; `mvs0_gdsc`/`mvsc_gdsc` model power domains.
- Dependencies: common QCOM clock framework helpers from `common.h`, PLL ops from `clk-alpha-pll.h`, branch/RCG helpers, GDSC support, and DT IDs from `qcom,videocc-sc7280.h`.
- Integration role: `video_cc_sc7280_probe()` maps MMIO via `qcom_cc_map()`, programs the PLL with `clk_lucid_pll_configure()`, then publishes clocks/power domains through `qcom_cc_really_probe()`.
- Risks: several `freq_tbl` entries share identical divider arguments while advertising different output rates, so correctness depends on hidden PLL post-rate behavior; no reset table is exposed; always assumes a single compatible and fixed register layout.
- Study notes: this is a compact “video island” clock controller pattern: parent maps, freq tables, branch gates, GDSCs, descriptor, OF match, probe.

## `sources/bpf-next/drivers/clk/qcom/videocc-sdm845.c`
Purpose: VideoCC driver for SDM845 with one Fabia PLL, one shared Venus source, multiple video/debug branches, and three GDSCs.

- Important symbols: `video_pll0_config` is minimal (`l`, `alpha` only); `video_cc_venus_clk_src` drives core clocks; `venus_gdsc`, `vcodec0_gdsc`, `vcodec1_gdsc` include `cxcs` arrays tying clock branches to power-collapse sequencing.
- Dependencies: QCOM common clock helpers, Fabia PLL ops, branch/RCG helpers, GDSC support, DT clock IDs.
- Integration role: exposes APB/QDSS/VENUS/VCodec clocks to consumers; `probe()` configures the PLL then hands the descriptor to the common probe path.
- Risks: commented-out even/odd PLL outputs show partially modeled hardware options; many branches have no explicit parent, so they are simple gates only; no runtime PM or always-on handling here.
- Study notes: older QCOM style compared with newer drivers: single source, richer debug clocks, explicit `BRANCH_VOTED` on core clocks.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm6350.c`
Purpose: SM6350 VideoCC driver with a Fabia PLL, explicit even post-divider clock, iris/sleep sources, branches, and two GDSCs.

- Important symbols: `video_pll0_out_even` is a separate exported postdiv clock; `DT_*` parent indices use DT-provided clock slots instead of `fw_name`; `qcom_branch_set_clk_en(regmap, 0x7018)` keeps `VIDEO_CC_XO_CLK` on.
- Dependencies: Fabia PLL/postdiv ops, QCOM branch/RCG/GDSC helpers, DT binding `qcom,sm6350-videocc.h`.
- Integration role: publishes clocks and power domains for MVS0/MVSC blocks; the probe performs PLL programming and forces one clock permanently enabled before registration.
- Risks: driver mutates live hardware state directly with a magic CBCR offset; no reset support; `F(240000000, ..., 1.5, ...)` relies on macro semantics supporting fractional HID divisors.
- Study notes: very close structurally to SC7280, but with explicit postdiv export and indexed parent data instead of firmware names.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm7150.c`
Purpose: SM7150 VideoCC driver for one Fabia PLL, iris/xo sources, several branches, and three GDSCs.

- Important symbols: `videocc_pll0_config`; `videocc_xo_clk_src` sourced from `DT_BI_TCXO_AO`; branch clocks for `mvs0`, `mvs1`, `mvsc`; `qcom_branch_set_clk_en(regmap, 0x984)` keeps XO clock alive.
- Dependencies: QCOM clock framework, Fabia PLL ops, RCG/branch/GDSC helpers, DT binding `qcom,sm7150-videocc.h`.
- Integration role: ties the video subsystem’s functional clocks to the common Qualcomm CC registration path and exports power domains for Venus/vcodec blocks.
- Risks: `videocc_parent_data_0` maps main/even/odd parents to the same PLL HW, so differentiation is encoded only by parent-map selector values; static globals are mutated in probe-time for always-on configuration.
- Study notes: naming differs (`videocc_*` instead of `video_cc_*`), but the common pattern remains descriptor-centric.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8150.c`
Purpose: SM8150 VideoCC driver with a Trion PLL, iris/core branches, resets, GDSCs, and explicit runtime PM wrapping.

- Important symbols: `video_pll0_config` for Trion PLL; `video_cc_sm8150_resets[]` exposes BCR/ARES controls; `probe()` enables runtime PM, resumes the device, configures PLL, sets XO always-on via `regmap_update_bits()`, then probes.
- Dependencies: QCOM clock/reset/GDSC framework plus Linux PM runtime.
- Integration role: unlike simpler drivers, this one ensures the controller block is powered during register access, then publishes clocks, resets, and power domains.
- Risks: manual `pm_runtime_put_sync()` error unwinding must stay paired with resume; direct magic-address XO enable is fragile; only a subset of video clocks are modeled compared with later SoCs.
- Study notes: this file is the first in the set where power management is part of probe correctness, not just optional infrastructure.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8250.c`
Purpose: SM8250 VideoCC driver with two Lucid PLLs, high-performance MVS0/MVS1 sources, read-only divider clocks, resets, and four GDSCs.

- Important symbols: dual PLL configs `video_pll0_config`/`video_pll1_config`; `video_cc_mvs0_clk_src` and `video_cc_mvs1_clk_src` reach >1 GHz; divider nodes use `clk_regmap_div_ro_ops`; resets include both BCRs and per-clock ARES signals.
- Dependencies: QCOM alpha PLL, branch, RCG, regmap-divider, reset, GDSC, runtime PM helpers.
- Integration role: models more hierarchical clocking: PLL -> RCG -> RO divider -> branch gate -> powered block; probe enables AHB/XO always-on clocks before common registration.
- Risks: `pm_runtime_put()` rather than `_sync()` on one error path differs from SM8150; read-only divider clocks assume firmware/hardware programs divisors elsewhere; no DT variant branching despite broad high-end use.
- Study notes: this is the transition to “compute/video accelerator” style clock trees with multiple core/c-subcore domains.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8350.c`
Purpose: SM8350/SC8280XP VideoCC driver supporting compatible-specific register/frequency differences on top of a dual-PLL design.

- Important symbols: alternate VCO tables and freq tables for `sc8280xp`; probe mutates `cmd_rcgr`, halt registers, PLL VCO tables, and freq tables when the compatible is `qcom,sc8280xp-videocc`; `video_cc_ahb_clk_src`, sleep/xo sources, four GDSCs, resets.
- Dependencies: QCOM clock framework, runtime PM, OF compatible checks, dt-bindings for clocks and resets.
- Integration role: one source file services two close hardware variants by patching global descriptors before `qcom_cc_really_probe()`.
- Risks: probe-time mutation of file-scope globals is non-reentrant and assumes one instance; variant-specific register offsets are hard-coded magic numbers; critical always-on clocks are enabled imperatively rather than declared in metadata.
- Study notes: useful example of pre-registration descriptor mutation for compatible variants in Qualcomm clock drivers.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8450.c`
Purpose: SM8450/SM8475 VideoCC driver using the newer `qcom_cc_probe()` path with driver data for PLLs and critical clocks.

- Important symbols: Lucid Evo/OLE PLL configs; `video_cc_sm8450_driver_data` advertises `alpha_plls` and `clk_cbcrs`; `use_rpm = true` moves power-management handling into the common probe path; GDSCs include parent relationships (`mvs0` depends on `mvs0c`, etc.).
- Dependencies: QCOM common probe framework, alpha PLL/RCG/branch/divider/reset/GDSC helpers.
- Integration role: the file mainly declares topology and metadata; `probe()` only swaps PLL register layouts/configs for SM8475 and delegates initialization to `qcom_cc_probe()`.
- Risks: compatible-based mutation of shared static PLL structs; clock arrays omit always-on clocks as exported nodes, relying instead on `clk_cbcrs`; correctness depends heavily on common-framework handling of `driver_data`.
- Study notes: this is the “descriptor + common probe” evolution of earlier manual probe logic.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8550.c`
Purpose: SM8550/SM8650/X1E80100 VideoCC driver with dual OLE PLLs, variant-specific rate tables, optional shift clocks, and metadata-driven common probing.

- Important symbols: three different `freq_tbl` variants for MVS0/MVS1; SM8650 probe path installs shift clocks and XO source entries into `video_cc_sm8550_clocks[]`; `video_cc_sm8550_driver_data.clk_cbcrs` swaps to a different critical-clock table for SM8650.
- Dependencies: QCOM common CC framework, OLE PLL ops, divider/branch/GDSC/reset helpers, OF compatible checks.
- Integration role: central clock controller for multiple related SoCs, with exported clocks conditionally expanded at probe time based on compatible.
- Risks: global mutable arrays/config structs are patched in probe, so multi-instance safety is weak; the source includes `qcom,sm8650-videocc.h` despite the filename being `sm8550`, signaling cross-SoC binding reuse; `VIDEO_CC_XO_CLK_SRC` is initially `NULL`, so users must match the right compatible.
- Study notes: best example here of variant-driven ABI surface changes inside the same driver.

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8750.c`
Purpose: SM8750 VideoCC driver for a newer single-PLL video block, adding freerun clocks and a custom register-configuration callback.

- Important symbols: Taycan ELU PLL (`video_cc_pll0`), `clk_mem_branch`-based `video_cc_mvs0_freerun_clk`, `clk_sm8750_regs_configure()` which tweaks shifter-done fields and bit `0x9f24[0]`, and `video_cc_sm8750_driver_data` carrying critical CBCRs plus the register-configure hook.
- Dependencies: QCOM CC framework, alpha PLL, branch, memory-ack branch ops, divider/mux/reset/GDSC helpers.
- Integration role: uses `qcom_cc_probe()` with richer driver data; exports only MVS0/MVS0C hierarchy, not dual pipelines like earlier flagship parts.
- Risks: custom register writes are magic-number based and poorly self-describing; init is `subsys_initcall`/manual `platform_driver_register()` rather than `module_platform_driver()`, changing init timing; resets use terse initializers that depend on struct field ordering.
- Study notes: this file shows the newest pattern in the subset: fewer clocks, more metadata, and pre-probe hardware conditioning through `clk_regs_configure`.

## `sources/bpf-next/drivers/clk/ralink/Kconfig`
Purpose: build-time selection for the two Ralink/MTMIPS clock drivers.

- Important symbols: `CLK_MT7621` and `CLK_MTMIPS`; both `select MFD_SYSCON`, both are `bool`, and default on their native SoCs.
- Dependencies: Kconfig symbols for SoC families (`SOC_MT7621`, `SOC_RT305X`, etc.) and `COMPILE_TEST`.
- Integration role: gates compilation of `clk-mt7621.o` and `clk-mtmips.o`.
- Risks: no tristate support, so these are always built-in when enabled; `CLK_MTMIPS` covers many SoCs with one symbol, so granularity is coarse.
- Study notes: the help text makes clear these are “basic clocks”, not full CCF feature parity with richer SoC clock controllers.

## `sources/bpf-next/drivers/clk/ralink/Makefile`
Purpose: maps Kconfig selections to object files.

- Important symbols: `obj-$(CONFIG_CLK_MT7621) += clk-mt7621.o`, `obj-$(CONFIG_CLK_MTMIPS) += clk-mtmips.o`.
- Dependencies: Kbuild object-selection mechanism.
- Integration role: thin bridge from configuration to compilation; no link-order subtleties beyond the two built-in objects.
- Risks: none visible beyond the coarse Kconfig split.
- Study notes: confirms there are only two driver translation units for the Ralink subset.

## `sources/bpf-next/drivers/clk/ralink/clk-mt7621.c`
Purpose: MT7621 clock and reset controller driver spanning early OF clock registration, runtime platform registration, fixed clocks, gates, and reset-controller support.

- Important symbols: `mt7621_clks_base[]` defines dynamic `xtal`, `cpu`, `bus` clocks with custom `recalc_rate`; `mt7621_fixed_clks[]` and `mt7621_gates[]` provide derived and gated outputs; `mt7621_clk_early[]` bridges early boot registration into the platform driver; reset logic is in `mt7621_rst`.
- Dependencies: syscon/regmap for system and memory-controller registers, generic CCF APIs, OF clock provider APIs, reset-controller framework, DT bindings for clock/reset IDs.
- Integration role: early init (`CLK_OF_DECLARE_DRIVER`) registers base clocks from the syscon node so consumers can resolve them before platform probing; later `mt7621_clk_probe()` reuses those early clocks, adds fixed/gate clocks, and registers the reset controller/provider.
- Risks: many paths use `BUG_ON`/implicit assumptions about hardware encoding; `mt7621_gate.bit_idx` stores a bitmask despite the name suggesting an index; early registration stores global pointers in `mt7621_clk_early[]`, so lifecycle and single-instance assumptions are baked in.
- Study notes: notable split-phase design: early clock provider for boot-critical roots, then fuller platform driver for gates and resets.

## `sources/bpf-next/drivers/clk/ralink/clk-mtmips.c`
Purpose: shared clock/reset driver for multiple older MTMIPS/Ralink SoCs, using per-SoC data tables plus SoC-specific `recalc_rate` callbacks.

- Important symbols: `struct mtmips_clk_data` parameterizes each compatible; `*_clks_base`, `*_fixed_clocks`, `*_factor_clocks`, `*_pherip_clks` define per-SoC topology; `mtmips_clk_init()` handles early OF registration, while `mtmips_clk_probe()` only installs reset support at platform time.
- Dependencies: syscon/regmap, CCF fixed/factor clocks, OF registration, reset-controller framework, many SoC-specific register layouts encoded in helper functions.
- Integration role: acts as the canonical root/peripheral clock provider for numerous legacy SoCs and adjusts MT7620 register fields during early init to preserve USB behavior in sleep (`mtmips_clk_regs_init()`).
- Risks: heavy use of `BUG()` for impossible register states; lots of global/static mutable arrays reused across compatibles; “pherip” typo is pervasive but harmless; probe does not re-register clocks, so the early path is mandatory for usable clocks.
- Study notes: this is largely a table-driven dispatcher around a common early-init scaffold, with rate logic embedded per family.

## `sources/bpf-next/drivers/clk/renesas/Kconfig`
Purpose: top-level Renesas clock configuration menu, selecting SoC- and family-specific clock drivers plus shared libraries.

- Important symbols: umbrella `CLK_RENESAS` auto-selects many subdrivers on Renesas architectures; subordinate symbols cover SoC CPG/MSSR implementations, generic helpers (`CLK_RENESAS_DIV6`, `CLK_RENESAS_CPG_MSTP`), and newer families like `CLK_RZG2L`, `CLK_RZV2H`, `CLK_RENESAS_VBATTB`.
- Dependencies: architecture symbols and helper driver symbols such as `RESET_CONTROLLER`.
- Integration role: defines the build matrix for the entire Renesas clock subsystem; many SoC symbols select family libraries automatically.
- Risks: typo-like indentation inconsistency around `CLK_R9A09G047/056/057`; the menu is broad and tightly coupled to arch symbols, so stale selects could create surprising build combinations under `COMPILE_TEST`.
- Study notes: the file shows Renesas’ layered organization: SoC frontends over reusable CPG/MSSR/divider libraries.

## `sources/bpf-next/drivers/clk/renesas/Makefile`
Purpose: Kbuild mapping for all Renesas clock controller objects.

- Important symbols: SoC objects (`r8a7742-cpg-mssr.o`, `clk-r8a7779.o`, etc.), family helpers (`rcar-gen2-cpg.o`, `rzg2l-cpg.o`), generic helpers (`clk-mstp.o`, `clk-div6.o`, `clk-vbattb.o`).
- Dependencies: Kconfig symbols declared in the Renesas Kconfig.
- Integration role: encodes the layering from platform-specific drivers to shared libraries through object selection.
- Risks: some configs intentionally map to the same object (`CLK_R8A77960` and `CLK_R8A77961` both to `r8a7796-cpg-mssr.o`), so readers must not assume one-file-per-compatible.
- Study notes: useful index for understanding which pieces are generic infrastructure versus per-SoC descriptors.

## `sources/bpf-next/drivers/clk/renesas/clk-div6.c`
Purpose: generic Renesas DIV6 clock implementation supporting enable/disable, divisor programming, parent selection, rate determination, and optional resume restoration.

- Important symbols: `struct div6_clock`; `cpg_div6_clock_ops`; `cpg_div6_register()` as the exported registration helper; `cpg_div6_clock_notifier_call()` restores state on `PM_EVENT_RESUME`.
- Dependencies: CCF core APIs, raw notifier chains, OF mapping/provider APIs, `clk-div6.h`.
- Integration role: reusable building block for SoC drivers exposing DIV6 clocks either via explicit registration or direct `CLK_OF_DECLARE`.
- Risks: resume notifier explicitly does not restore parent selection for multi-parent clocks; `cpg_div6_register()` compacts parent arrays in place, mutating the caller’s `parent_names`; direct `readl`/`writel` access assumes MMIO side effects are simple.
- Study notes: the rate-selection logic is richer than many legacy drivers here, iterating parents and divisor ranges to satisfy `clk_rate_request`.

## `sources/bpf-next/drivers/clk/renesas/clk-div6.h`
Purpose: small public header exporting the DIV6 registration helper.

- Important symbols: `cpg_div6_register(...)`.
- Dependencies: implied `struct clk`, `void __iomem`, and notifier types from includers.
- Integration role: interface boundary between generic DIV6 implementation and SoC-specific CPG/MSSR drivers.
- Risks: no include of the dependent type definitions here, so includers must already have the right kernel headers; minimal API surface means most behavior is hidden in the `.c`.
- Study notes: pure declaration header; all semantics live in `clk-div6.c`.

## `sources/bpf-next/drivers/clk/renesas/clk-emev2.c`
Purpose: early-init EMMA Mobile EV2 clock support that also pokes SMU reset/clock-selection registers directly.

- Important symbols: global `smu_base`; `emev2_smu_init()` deasserts resets and programs STI clock source; `emev2_smu_clkdiv_init()` and `emev2_smu_gclk_init()` register divider and gate clocks from DT nodes.
- Dependencies: MMIO access, OF matching/mapping, CCF divider/gate registration.
- Integration role: provides simple DT-declared clocks and performs one-time SMU setup before those clocks are consumed.
- Risks: pervasive `BUG_ON` for missing nodes/mappings; uses a global MMIO pointer and no teardown; direct reset deassertion in clock init couples policy and clock registration tightly.
- Study notes: much more ad hoc than later Renesas drivers; this is essentially boot firmware handoff cleanup plus small clock providers.

## `sources/bpf-next/drivers/clk/renesas/clk-mstp.c`
Purpose: generic Renesas MSTP module-stop clock library plus PM-domain attachment helpers.

- Important symbols: `struct mstp_clock_group`, `struct mstp_clock`; `cpg_mstp_clock_endisable()` handles stop-bit writes and status polling; `cpg_mstp_clocks_init()` builds a onecell provider from DT; `cpg_mstp_add_clk_domain()` creates an always-on genpd whose attach hook wires PM clocks.
- Dependencies: CCF, OF, IO polling, PM clock helpers, generic PM domains.
- Integration role: core infrastructure for many Renesas SoCs where module clocks are controlled by stop registers and consumers need PM-clock integration.
- Risks: memory allocated during OF init is intentionally leaked for lifetime of system; 8-bit vs 32-bit register width must match compatible exactly; PM-domain provider state is stored in single global initdata pointers, so only one domain is handled by this helper instance.
- Study notes: key library file for understanding Renesas clock/power integration; many SoC drivers call `cpg_mstp_add_clk_domain(np)` after publishing clocks.

## `sources/bpf-next/drivers/clk/renesas/clk-r8a73a4.c`
Purpose: r8a73a4 core CPG clock driver registering fixed-factor and divider-table clocks from hardware register state.

- Important symbols: `div4_clks[]` plus `div4_div_table`; `r8a73a4_cpg_register_clock()` interprets names such as `main`, `pll0`, `pll1`, `pll2[s|h]`, `z`, `z2`, and div4 outputs.
- Dependencies: Renesas CCF helpers, OF MMIO mapping, divider-table registration, DT `clock-output-names`.
- Integration role: early OF clock provider for SoC root clocks; later MSTP/module clocks depend on the names it exports.
- Risks: heavy name-based dispatch; unsupported or unexpected PLL2 parent encodings return errors; configurable multipliers are modeled as fixed factors only, so runtime rate changes are not supported.
- Study notes: classic Renesas pattern: infer topology from clock name strings rather than hard-coded indices.

## `sources/bpf-next/drivers/clk/renesas/clk-r8a7740.c`
Purpose: r8a7740 core CPG clock provider with mode-pin-dependent root selection and several fixed/divider clocks.

- Important symbols: global `cpg_mode`; `r8a7740_cpg_register_clock()` handles `r`, `system`, `pllc0/1/2`, `usb24s`, and a set of div4 clocks.
- Dependencies: OF property `renesas,mode`, CCF fixed-factor/divider-table APIs, MMIO access.
- Integration role: computes the SoC root and peripheral clocks from mode pins and register state, then publishes a onecell provider.
- Risks: missing `renesas,mode` is only warned about; clock behavior depends on global initdata `cpg_mode`; PLLs are fixed-factor abstractions despite configurable hardware.
- Study notes: unlike some peers, this driver uses a DT property instead of reading reset/mode pins through a shared RST helper.

## `sources/bpf-next/drivers/clk/renesas/clk-r8a7778.c`
Purpose: r8a7778 CPG driver deriving PLL multipliers and downstream divisors entirely from hardware mode pins.

- Important symbols: `r8a7778_rates[]` and `r8a7778_divs[]`; `cpg_mode_rates` and `cpg_mode_divs` encode selected table indices; `cpg_mstp_add_clk_domain(np)` links the published clocks with MSTP PM-domain handling.
- Dependencies: `rcar_rst_read_mode_pins()`, fixed-factor CCF registration, OF onecell provider.
- Integration role: publishes root clocks like `plla`, `pllb`, `b`, `p`, `s`, etc. for later module-clock consumers.
- Risks: `BUG_ON(!(mode & BIT(19)))` hard-fails on unexpected mode-pin state; entirely fixed-factor, so no runtime programmability; name matching is again string-driven.
- Study notes: simple table-driven mode decode, representative of early R-Car clock setup before richer CPG/MSSR libraries.

## `sources/bpf-next/drivers/clk/renesas/clk-r8a7779.c`
Purpose: r8a7779 CPG driver calculating PLLA and downstream clocks from mode pins, with fixed ratios documented in comments.

- Important symbols: `cpg_clk_configs[]` for divider sets, `cpg_plla_mult[]` for PLLA ratios, `r8a7779_cpg_register_clock()` for `plla`, `z`, `zs`, `s`, `s1`, `p`, `b`, `out`.
- Dependencies: `rcar_rst_read_mode_pins()`, fixed-factor clock registration, DT bindings for clock counts.
- Integration role: provides core clocks and also opts into MSTP clock-domain integration via `cpg_mstp_add_clk_domain(np)`.
- Risks: fixed compile-time tables assume the documented mode-pin matrix is exhaustive; no MMIO reads, so actual register overrides would be invisible.
- Study notes: cleaner than `r8a7778` because the encoded ratios are documented in a detailed comment block.

## `sources/bpf-next/drivers/clk/renesas/clk-rz.c`
Purpose: RZ/A1 CPG driver registering PLL and a small number of derived clocks, with mode-pin reads done through direct physical ioremap.

- Important symbols: `rz_cpg_read_mode_pins()` maps `PPR0`/`PIBC0` directly to read a mode strap; `rz_cpg_register_clock()` supports `pll`, `i`, and `g`.
- Dependencies: direct physical MMIO, OF clock provider API, fixed-factor clocks, Renesas MSTP clock-domain helper.
- Integration role: very early root-clock provider for the RZ/A1 family; later module clocks are attached via `cpg_mstp_add_clk_domain(np)`.
- Risks: hard-coded physical addresses and `BUG_ON` on ioremap failure; comment admits `i` and `g` are approximated as fixed current-speed clocks rather than fully modeled variable clocks.
- Study notes: explicitly a bring-up-oriented simplification, not a full-featured dynamic clock driver.

## `sources/bpf-next/drivers/clk/renesas/clk-sh73a0.c`
Purpose: SH73A0 CPG driver with multiple PLLs, div4 clocks, a special Z divider table, and DSI PHY clocks derived from register multipliers.

- Important symbols: `div4_clks[]`, `div4_div_table`, `z_div_table`; `sh73a0_cpg_register_clock()` recognizes `main`, `pll0-3`, `dsi0phy`, `dsi1phy`, `z`, and div4 outputs; init writes fixed values to SDHI clock control registers before registration.
- Dependencies: MMIO, OF, divider-table/fixed-factor CCF APIs.
- Integration role: publishes the core SH73A0 clocks with register-derived parents/multipliers so downstream devices and MSTP clocks can reference them.
- Risks: side-effectful initialization of SDHI clocks is embedded in probe/init; PLL enable interpretation is partial (`/* XXX: enable bit? */`); DSI PHY multiplier extraction is hardware-specific and opaque.
- Study notes: among the more feature-rich older Renesas root-clock drivers in this subset.

## `sources/bpf-next/drivers/clk/renesas/clk-vbattb.c`
Purpose: platform driver for the Renesas VBATTB always-on clock block, exporting a small clock tree around the RTC battery domain.

- Important symbols: `vbattb_clk_validate_load_capacitance()` maps DT capacitance values to hardware fields; probe creates `xc`, `xbyp`, `mux`, and critical `vbattclk`; `vbattb_clk_action()` handles reset reassertion, runtime-PM put, and provider removal on cleanup.
- Dependencies: runtime PM, reset controller API, devm CCF registration helpers, OF provider API, DT binding `renesas,r9a08g045-vbattb.h`.
- Integration role: turns a standalone VBATTB block into a proper clock provider with one critical output that must remain on for RTC counting.
- Risks: accepted capacitance values are narrowly hard-coded; cleanup logs “Failed to de-assert reset!” while actually asserting it; mux/gate setup depends on the presence of parent fwname `rtx`.
- Study notes: modern managed-resource style, unlike the legacy `CLK_OF_DECLARE` Renesas files.

## `sources/bpf-next/drivers/clk/renesas/r7s9210-cpg-mssr.c`
Purpose: R7S9210 CPG/MSSR description file defining early clocks, core clocks, module clocks, and a custom register callback for RZ/A2-style hardware.

- Important symbols: `r7s9210_early_core_clks`, `r7s9210_core_clks`, `r7s9210_mod_clks`; `ratio_tab[]` plus `r7s9210_update_clk_table()` rewrite divider values based on `FRQCR` and external clock rate; `rza2_cpg_clk_register()` implements custom `.main` and `.pll`.
- Dependencies: Renesas CPG/MSSR framework (`renesas-cpg-mssr.h`), DT clock IDs, MMIO read of `CPG_FRQCR`.
- Integration role: data-driven frontend consumed by the generic CPG/MSSR core; early init uses `cpg_mssr_early_init()`.
- Risks: illegal `FRQCR` values trigger `BUG_ON(1)`; divider tables are mutated globally at init based on runtime state; `cpg_mode` is inferred partly from `extal` rate, coupling board input frequency to mode logic.
- Study notes: demonstrates how Renesas newer families moved from hand-written clock registration to declarative CPG/MSSR descriptors plus callback hooks.

## `sources/bpf-next/drivers/clk/renesas/r8a7742-cpg-mssr.c`
Purpose: r8a7742 CPG/MSSR descriptor file for a Gen2 R-Car SoC.

- Important symbols: `r8a7742_core_clks[]` mixes `DEF_INPUT`, `DEF_BASE`, `DEF_FIXED`, and `DEF_DIV6P1`; `r8a7742_mod_clks[]` enumerates module-to-core clock bindings; `r8a7742_crit_mod_clks[]` marks watchdog and GIC clocks critical; `r8a7742_cpg_mssr_init()` selects PLL config from mode pins.
- Dependencies: `renesas-cpg-mssr.h`, `rcar-gen2-cpg.h`, DT binding IDs, `rcar_rst_read_mode_pins()`.
- Integration role: feeds the generic Renesas CPG/MSSR framework with SoC-specific topology and initialization parameters.
- Risks: PLL tables are mode-pin dependent and assume the documented matrix is exhaustive; many module clocks reference each other via `MOD_CLK_ID`, so binding IDs are part of the internal ABI.
- Study notes: representative Gen2 descriptor: mostly declarative, with only a small init callback.

## `sources/bpf-next/drivers/clk/renesas/r8a7743-cpg-mssr.c`
Purpose: r8a7743/r8a7744 Gen2 CPG/MSSR descriptor with a compatible-specific tweak for the ZG divider.

- Important symbols: `r8a7743_core_clks[]` is `__initdata` rather than `const` because `r8a7743_cpg_mssr_init()` may mutate `R8A7743_CLK_ZG` divisor to `5` for `r8a7744`; `r8a7743_mod_clks[]` and `r8a7743_crit_mod_clks[]` describe module clocks and critical modules.
- Dependencies: Renesas CPG/MSSR framework, Gen2 CPG helper, OF compatible matching, mode-pin read helper.
- Integration role: supplies the shared framework with topology plus a small runtime specialization for the R8A7744 variant.
- Risks: in-place mutation of a global initdata clock table based on compatible; long module-clock table means binding mismatches are easy to introduce; mode-dependent PLL config remains external to the table via callback.
- Study notes: good example of one descriptor serving two close compatibles with a single divisor override.

## `sources/bpf-next/drivers/clk/renesas/r8a7745-cpg-mssr.c`
Purpose: r8a7745 Gen2 CPG/MSSR descriptor for a lighter SoC variant with fewer modules and a slightly different PLL0 treatment.

- Important symbols: `cpg_pll_configs[]` includes explicit `PLL0 mult` because `rcar_gen2_cpg_init(..., 3, ...)` uses a different PLL0 divider model; `r8a7745_core_clks[]` exports `z2`, `zg`, `zx`, `zs`, `hp`, etc.; critical modules are RWDT and INTC-SYS.
- Dependencies: Renesas CPG/MSSR and Gen2 helper libraries, mode-pin read helper, DT IDs.
- Integration role: declarative description consumed by the generic framework to register root and module clocks.
- Risks: only mode combinations with `MD19=1` are documented in comments/tables; like other descriptors, all module numbers are fixed ABI and easy to drift from hardware docs if edited carelessly.
- Study notes: mostly parallel to `r8a7742`/`r8a7743`, but with SoC-specific clock inventory and PLL table.

## `sources/bpf-next/drivers/clk/renesas/r8a77470-cpg-mssr.c`
Purpose: r8a77470 Gen2 CPG/MSSR descriptor with a smaller clock/module set and a different PLL configuration matrix.

- Important symbols: `r8a77470_core_clks[]` includes `sdh/sd0/sd1/qspi/rcan` plus fixed clocks like `z2`, `zx`, `zs`, `zb3`; `r8a77470_mod_clks[]` maps the SoC’s available peripherals; `cpg_pll_configs[]` documents the valid mode-pin combinations and marks one as invalid.
- Dependencies: Renesas CPG/MSSR framework, Gen2 helper, mode-pin read helper, DT clock IDs.
- Integration role: another data-only SoC frontend for the shared CPG/MSSR infrastructure.
- Risks: “prohibited setting” is represented by an empty table entry but not explicitly rejected before `rcar_gen2_cpg_init()` is called; module set is reduced relative to sibling SoCs, so driver reuse assumptions can be wrong.
- Study notes: useful contrast with the larger Gen2 descriptor files: same framework, thinner inventory, different PLL math.
