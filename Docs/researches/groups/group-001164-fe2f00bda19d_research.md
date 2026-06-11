## `sources/bpf-next/drivers/clk/renesas/r9a06g032-clocks.c`
- Purpose: full clock/sysctrl driver for R9A06G032. It describes the SoC clock tree in `r9a06g032_clocks[]`, registers clocks with the common clock framework, exposes one DMAMUX helper, sets USB host/device mode, installs restart handling, and creates a simple PM domain provider.
- Important symbols: compact register encoders `struct regbit` and `RB()`, per-clock descriptor `struct r9a06g032_clkdesc`, clock kinds `K_GATE/K_FFC/K_DIV/K_BITSEL/K_DUALGATE`, and the large descriptor table that mixes fixed-factor, divider, normal gate, UART selector, and UART dual-gate entries.
- Runtime logic: `clk_rdesc_set/get()` abstract raw bit access; `r9a06g032_clk_gate_set()` implements the SoC-specific enable sequence (gate, deassert reset, `udelay(5)`, set `ready`, clear `midle`); dividers use `recalc/determine/set_rate`; UARTs use a two-layer model with `bitsel` plus `dualgate` to switch both parent and active gate.
- Dependencies/integration: uses Linux CCF, OF clock provider APIs, generic PM domains, `pm_clk_*`, restart/sys-off, and DT binding IDs from `dt-bindings/clock/r9a06g032-sysctrl.h`. `sysctrl_priv` backs exported `r9a06g032_sysctrl_set_dmamux()`.
- Risks/study notes: ordering in `r9a06g032_clocks[]` matters because parents are resolved from earlier registrations and UART dual-gates depend on prior `K_BITSEL` entries; some registrations return `NULL` on failure but probe does not visibly abort per-clock; divider programming sets bit 31 and does not wait for hardware completion; the UART/P2 divider “hack” intentionally refuses retuning shared clocks.

## `sources/bpf-next/drivers/clk/renesas/r9a07g043-cpg.c`
- Purpose: descriptor-only CPG definition for RZ/G2UL `r9a07g043`, supplying core clocks, module clocks, resets, critical resources, and PM exceptions to the shared `rzg2l-cpg` framework.
- Important symbols: `enum clk_ids` separates DT-exported core clocks, internal helper clocks, and `MOD_CLK_BASE`; divider tables `dtable_1_8`/`dtable_1_32`; SDHI mux metadata `SEL_SDHI*`, `SEL_SDHI*_STS`, `sel_sdhi`, `mtable_sdhi`.
- Dependencies/integration: all real behavior comes from macros and helpers in `rzg2l-cpg.h`; this file contributes `r9a07g043_cpg_info`, which the generic driver can consume to register clocks/resets and enforce critical/no-PM lists.
- Configuration split: `#ifdef CONFIG_ARM64` vs `CONFIG_RISCV` changes both internal clocks and module/reset inventory, so one source supports two CPU-family variants with different visible hardware.
- Risks/study notes: correctness is almost entirely in numeric tables and IDs, so off-by-one ID mistakes or mismatched `num_hw_mod_clks`/`num_resets` are high impact; SDHI clocks depend on notifier-backed mux handling from shared code, not visible here.

## `sources/bpf-next/drivers/clk/renesas/r9a07g044-cpg.c`
- Purpose: shared CPG data source for RZ/G2L `r9a07g044` and optionally RZ/G2LC `r9a07g054`, again relying on `rzg2l-cpg` common code.
- Important symbols: shared `core_clks.common`/`mod_clks.common` plus optional `drp` extensions under `CONFIG_CLK_R9A07G054`; extra muxes for GPU (`SEL_GPU2`) and DSI/PLL5; `r9a07g044_cpg_info` and `r9a07g054_cpg_info` expose different counts over mostly shared arrays.
- Dependencies/integration: includes two DT binding headers because one source serves both SoC IDs; uses `rzg2l_cpg_sd_clk_mux_notifier` and shared clock descriptor macros from `rzg2l-cpg.h`.
- Configuration role: tables describe a richer multimedia pipeline than `r9a07g043` with GPU, CRU, MIPI DSI, LCDC, and optional DRP/STPAI clocks for `g054`.
- Risks/study notes: shared-array design is compact but easy to miscount; `LAST_DT_CORE_CLK` is taken from `r9a07g054`, so consumers must rely on the matching `*_cpg_info` object, not the filename, to know which subset is active.

## `sources/bpf-next/drivers/clk/renesas/r9a08g045-cpg.c`
- Purpose: CPG description for RZ/G3S. It defines G3S-specific register layouts and clock selection/status fields, then feeds those into the generic `rzg2l-cpg` machinery.
- Important symbols: G3S register pack macros (`G3S_DIVPL2B`, `G3S_SEL_SDHI*`, status companions), custom helper macro `DEF_G3S_MUX`, three SDHI mux+divider paths, and `DEF_G3S_PLL` / `DEF_G3S_DIV` entries in `r9a08g045_core_clks`.
- Dependencies/integration: relies on `rzg2l-cpg.h` for descriptor types and runtime registration; module/reset tables bind many peripherals to bus-stop bits via `MSTOP(...)`.
- Integration role: unlike earlier RZ/G2L files, this one explicitly models status-backed dividers/muxes for SD and PLL4-derived clocks, plus PCIe/I3C/VBAT additions in module/reset tables.
- Risks/study notes: SD clocks include notifier hooks and explicit high/low frequency thresholds in `DEF_G3S_DIV`; those constraints live in descriptors, so table mistakes can silently create unstable retiming behavior.

## `sources/bpf-next/drivers/clk/renesas/r9a08g046-cpg.c`
- Purpose: minimal CPG description for RZ/G3L, using the same `rzg2l-cpg` framework but exposing a much smaller hardware set.
- Important symbols: only a few external inputs, two PLLs, three divider-based output clocks (`P0/P1/P3`), a small module list, and a small reset list. DT clock IDs come from `renesas,r9a08g046-cpg.h`.
- Dependencies/integration: uses `DEF_G3S_DIV` even though this is G3L; the runtime expectation is that `rzg2l-cpg` understands those descriptors and status registers.
- Integration role: acts as a compact board-support layer that maps bus-stop bits and reset bits for only the enumerated blocks, while still advertising `num_hw_mod_clks` and reset count based on binding IDs that exceed the visible tables.
- Risks/study notes: the file is intentionally sparse, so `num_hw_mod_clks = R9A08G046_BSC_X_BCK_BSC + 1` and reset count ending at `BSC_X_PRESET_BSC` imply hardware IDs not described in this excerpt; consumers must not assume the local tables are exhaustive.

## `sources/bpf-next/drivers/clk/renesas/r9a09g011-cpg.c`
- Purpose: RZ/V2M CPG/MSSR description layered on `rzg2l-cpg`, with core clocks built from a main clock, PLL1/PLL2/PLL4, read-only dividers, and several mux-selected peripheral domains.
- Important symbols: local register packs (`DIV_A/B/D/E/W`, `SEL_*`), PLL4 SAMPLL configuration constants, mux parent tables for CSI/SDI/W, and large module/reset inventories centered on SDI/eMMC/ETH/USB/timer/peripheral groups.
- Dependencies/integration: imports `r9a09g011-cpg.h` IDs and shared registration semantics from `rzg2l-cpg.h`; module clocks use `DEF_MOD`/`DEF_COUPLED`, resets mix `DEF_RST` and `DEF_RST_MON`.
- Integration role: supplies a pure data model for the generic driver; no `no_pm_mod_clks` or critical resets array beyond what `rzg2l_cpg_info` needs.
- Risks/study notes: many muxes are writable (`DEF_MUX`) while dividers are read-only (`DEF_DIV_RO`), so runtime rate change ability is asymmetric; `LAST_DT_CORE_CLK = 0` suggests only module clocks may be intended for DT consumers in this variant.

## `sources/bpf-next/drivers/clk/renesas/r9a09g047-cpg.c`
- Purpose: RZ/G3E CPG description built on `rzv2h-cpg`, not `rzg2l-cpg`. It defines richer multi-domain PLL, divider, SMUX, CSDIV, module-clock, and reset metadata for a higher-end SoC.
- Important symbols: internal PLL families (`PLLCA55`, `PLLCM33`, `PLLDTY`, `PLLCLN`, `PLLETH`, `PLLVDO`), SMUX parent sets for Ethernet and XSPI, derived fixed/div clocks, and the dense `rzv2h_mod_clk` table using bank/bit style indices instead of `MSTOP(...)`.
- Dependencies/integration: depends on `rzv2h-cpg.h` for descriptor macros like `DEF_SMUX`, `DEF_DDIV`, `DEF_MOD_MUX_EXTERNAL`, and on DT binding `renesas,r9a09g047-cpg.h`.
- Integration role: exports `struct rzv2h_cpg_info` with `num_hw_mod_clks = 28 * 16` and `num_mstop_bits = 208`, so the generic backend likely treats module slots as dense banked hardware indices rather than sparse IDs.
- Risks/study notes: the module clock table encodes many related clocks as separate entries sharing one bus-stop bit; auditing enable/reset interactions requires reading the shared `rzv2h-cpg` runtime, not this file alone.

## `sources/bpf-next/drivers/clk/renesas/r9a09g056-cpg.c`
- Purpose: RZ/V2N CPG description on the same `rzv2h-cpg` infrastructure, extending the `g047` pattern with DSI and GPU PLLs plus more video/ISP/display clocks.
- Important symbols: `RZV2H_CPG_PLL_DSI_LIMITS(...)` creates PLL-DSI constraints used by `PLL_PACK_LIMITS`; new internal clocks include `CLK_PLLDSI_GEAR`, `CLK_PLLGPU_GEAR`, `CLK_PLLETH_LPCLK_GEAR`, multiple CRU/ISP branches, and `DEF_FIXED_MOD_STATUS` for `spi_clk_spi`.
- Dependencies/integration: uses `linux/clk/renesas.h` plus `rzv2h-cpg.h`; all behavioral semantics for PLLDSI, fixed-mod-status, and gear clocks are delegated to shared helpers.
- Integration role: descriptor tables add CRU1, ISP, DSI, LCDC, and GPU clocks/resets over the G3E-style base and expose them through `r9a09g056_cpg_info`.
- Risks/study notes: many clocks are “NO_PM” or tied to grouped bus-stop bits, so power-management behavior is descriptor-sensitive; PLLDSI limits are defined locally, but enforcement happens in shared code.

## `sources/bpf-next/drivers/clk/renesas/r9a09g057-cpg.c`
- Purpose: RZ/V2H(P) CPG description, very close to `r9a09g056` but with additional CRU instances and dual USB3 core/ref clocks.
- Important symbols: extra internal clocks `CLK_PLLVDO_CRU2/CRU3`, extra core outputs `USB3_1_REF_ALT_CLK_P` and `USB3_1_CLKCORE`, and expanded module/reset tables for CRU2/CRU3 and USB3_1.
- Dependencies/integration: same `rzv2h-cpg` abstractions as `g056`; same local divider tables and PLLDSI limit pattern, but using `rzv2h_cpg_pll_dsi_limits`.
- Integration role: largely a superset variant; table layout mirrors `g056`, which makes diffing these two files useful when studying SoC feature growth.
- Risks/study notes: because the file is near-duplicate of `g056`, regression risk is mostly copy-edit drift in IDs, reset bank coordinates, and `BUS_MSTOP` groupings rather than algorithmic logic.

## `sources/bpf-next/drivers/clk/renesas/r9a09g077-cpg.c`
- Purpose: custom CPG/MSSR implementation for `r9a09g077`/`r9a09g087` using `renesas-cpg-mssr`, with local clock-type extensions for special divider/mux/FSELXSPI behavior.
- Important symbols: packed register-address scheme `RZT2H_REG_CONF()` splits block and offset; custom clock types `CLK_TYPE_RZT2H_DIV/MUX/FSELXSPI`; helper registration functions `r9a09g077_cpg_div_clk_register`, `_mux_clk_register`, `_fselxspi_div_clk_register`, and dispatcher `r9a09g077_cpg_clk_register`.
- Special logic: `r9a09g077_cpg_fselxspi_determine_rate()` searches divider table entries while respecting hardware coupling between `DIVSELXSPIx` parent speed (600 vs 800 MHz) and allowed `FSELXSPIx` divisors.
- Dependencies/integration: plugs into generic MSSR via `struct cpg_mssr_info` and callback `cpg_clk_register`; module clocks use `struct mssr_mod_clk`, not `rzg2l`/`rzv2h` descriptors.
- Risks/study notes: rate selection is nontrivial and assumes parent clocks expose fixed-factor `div` values reachable through `to_clk_fixed_factor`; if parent composition changes in shared code, the XSPI logic could break subtly.

## `sources/bpf-next/drivers/clk/renesas/rcar-cpg-lib.c`
- Purpose: shared helper library for R-Car CPG implementations, mainly around register RMW, PM notifiers, and composite SD/RPC clock registration.
- Important symbols: global `cpg_lock`; `cpg_reg_modify()` for serialized bit updates; `cpg_simple_notifier_*()` saves/restores one register across suspend/resume; registration helpers `cpg_sdh_clk_register`, `cpg_sd_clk_register`, `cpg_rpc_clk_register`, `cpg_rpcd2_clk_register`.
- Dependencies/integration: used by `rcar-gen3-cpg.c` and `rcar-gen4-cpg.c`; relies directly on common clock framework composite/divider/gate APIs and raw PM notifier chains.
- Behavioral notes: `cpg_sdh_div_table` intentionally contains “recommended” and “broken firmware” encodings; `cpg_rpc_clk_register()` combines divider+gate under one notifier because both RPC/RPCD2 share `RPCCKCR`.
- Risks/study notes: suspend/resume restore is blind writeback of saved register value, so it assumes no other agent legitimately changed the register while suspended.

## `sources/bpf-next/drivers/clk/renesas/rcar-cpg-lib.h`
- Purpose: public header for the small R-Car CPG helper library.
- Important symbols: exported `cpg_lock`, `struct cpg_simple_notifier`, `cpg_reg_modify()`, notifier registration helper, and four clock registration entry points for SDH/SD/RPC/RPCD2.
- Dependencies/integration: consumed by R-Car generation-specific CPG drivers; no policy, only declarations and the notifier struct layout.
- Study notes: useful as the minimal contract between generic helper code and Gen3/Gen4 implementations.

## `sources/bpf-next/drivers/clk/renesas/rcar-gen2-cpg.c`
- Purpose: generation-specific clock registration backend for R-Car Gen2, building fixed-factor, custom Z, RCAN, ADSP, and SD-related clocks from `cpg_core_clk` descriptors plus PLL/mode configuration captured at init.
- Important symbols: custom clock implementations `cpg_z_clk`, `cpg_rcan_clk_register()`, `cpg_adsp_clk_register()`, clock-type switch in `rcar_gen2_cpg_clk_register()`, and init-time globals `cpg_pll_config`, `cpg_pll0_div`, `cpg_mode`, `cpg_quirks`.
- Dependencies/integration: called from generic `renesas-cpg-mssr` flow via `rcar_gen2_cpg_clk_register`; uses local helper header `rcar-gen2-cpg.h` and SoC quirk matching through `soc_device_match`.
- Behavioral notes: Z clock retuning requires a KICK sequence with polling; SD/SDH clocks are divider-table based; `CLK_TYPE_GEN2_QSPI` chooses divisor from mode pins; `PLL0` may come from config or hardware register depending on SoC.
- Risks/study notes: global init state must be set before registration; quirk `SD_SKIP_FIRST` mutates SD divider table selection for one SoC, so debugging wrong SD rates should start with `cpg_mode` and matched quirks.

## `sources/bpf-next/drivers/clk/renesas/rcar-gen2-cpg.h`
- Purpose: interface/header for R-Car Gen2 CPG backend.
- Important symbols: `enum rcar_gen2_clk_types`, PLL config struct `rcar_gen2_cpg_pll_config`, and exported init/registration prototypes.
- Dependencies/integration: extends the generic `CLK_TYPE_CUSTOM` space used by `cpg_core_clk` descriptors in SoC-specific tables.
- Study notes: the header shows which clock behaviors Gen2 supports natively; anything outside this enum must be implemented elsewhere.

## `sources/bpf-next/drivers/clk/renesas/rcar-gen3-cpg.c`
- Purpose: R-Car Gen3 clock registration backend. It mixes fixed-factor clocks with custom PLL, Z/ZG, R clock, MDSEL/RCKSEL, SD/SDH, and RPC-family handling.
- Important symbols: custom `cpg_pll_clk` with runtime multiplier changes through `CPG_PLL0CR/PLL2CR`; custom `cpg_z_clk`; use of shared helpers from `rcar-cpg-lib.c`; init globals `cpg_pll_config`, `cpg_clk_extalr`, `cpg_mode`, `cpg_quirks`.
- Dependencies/integration: plugs into `renesas-cpg-mssr`; imports `rcar-cpg-lib.h` for SD/RPC and notifier support; SoC quirk `RCKCR_CKSEL` changes how RCLK parent selection is initialized and preserved.
- Behavioral notes: `rcar_gen3_cpg_clk_register()` is a large type switch that interprets descriptor `parent`, `div`, `offset`, and sometimes high/low 16-bit packing to choose parents/dividers from mode pins or RCKCR state.
- Risks/study notes: several paths depend on boot-time strap bits (`cpg_mode`) or preprogrammed register values; bugs here are often configuration-sensitive rather than universal.

## `sources/bpf-next/drivers/clk/renesas/rcar-gen3-cpg.h`
- Purpose: interface and type extension header for R-Car Gen3 CPG.
- Important symbols: `enum rcar_gen3_clk_types`, descriptor-construction macros such as `DEF_GEN3_MDSEL`, `DEF_GEN3_OSC`, `DEF_GEN3_RCKSEL`, `DEF_FIXED_RPCSRC_*`, PLL config struct, and key register offsets `CPG_RPCCKCR`/`CPG_RCKCR`.
- Dependencies/integration: SoC-specific clock tables use these macros to encode compact parent/divider/mode-pin relationships consumed by `rcar-gen3-cpg.c`.
- Study notes: many Gen3 descriptor encodings multiplex two parents or dividers into one field, so reading the macros is necessary before interpreting a SoC’s clock table.

## `sources/bpf-next/drivers/clk/renesas/rcar-gen4-cpg.c`
- Purpose: R-Car Gen4 registration backend, evolving the Gen3 model with multiple fractional PLL formats, richer Z-clock register placement, SDSRC interpretation, and shared SD/RPC helper reuse.
- Important symbols: fractional PLL support in `cpg_pll_8_25_*` and `cpg_pll_9_24_*`, register offsets for PLL1/2/3/4/6 CR0/CR1 pairs, `CPG_PLLxCR0_KICK` flow, and `cpg_z_clk_register()` that maps offsets into `FRQCRC0/FRQCRC1/FRQCRB`.
- Dependencies/integration: built atop `renesas-cpg-mssr` and `rcar-cpg-lib`; SoC-specific descriptor tables encode whether a PLL is fixed or variable fractional (`CLK_TYPE_GEN4_PLL_F8_25`, etc.).
- Behavioral notes: variable 8.25 PLLs can set rates; 9.24 variable PLLs are explicitly not supported and fall back to fixed-rate recalc-only behavior.
- Risks/study notes: register format differences across PLL types are easy to misuse; offset-based Z-clock register selection rejects offsets `>= 96`, so descriptor correctness matters.

## `sources/bpf-next/drivers/clk/renesas/rcar-gen4-cpg.h`
- Purpose: interface/header for R-Car Gen4 CPG backend.
- Important symbols: `enum rcar_gen4_clk_types`, helper macros for SD/MDSEL/OSC/PLL/Z descriptor creation, `struct rcar_gen4_cpg_pll_config`, and exported register offsets used by SoC tables.
- Dependencies/integration: consumed by Gen4 SoC CPG table files and by `rcar-gen4-cpg.c`.
- Study notes: the enum highlights Gen4’s main additions over Gen3: fractional PLL types and SDSRC clock support.
