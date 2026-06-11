## `sources/bpf-next/drivers/clk/imx/clk-imx8mq.c`
- Purpose: monolithic Common Clock Framework (CCF) driver for i.MX8MQ CCM/anatop, building the full clock tree in `imx8mq_clocks_probe()`.
- Important symbols: dozens of parent selector tables (`imx8mq_*_sels`), shared gate refcounts (`share_count_sai*`, `share_count_dcss`, `share_count_nand`), global `clk_hw_data`/`hws`, and the final CPU clock `IMX8MQ_CLK_ARM`.
- Dependencies: dt-bindings from `imx8mq-clock.h`, Linux CCF, DT clock lookups (`imx_get_clk_hw_by_name`), anatop mapping via `of_find_compatible_node("fsl,imx8mq-anatop")`, many local helpers from `clk.h` such as `imx8m_clk_hw_composite*`, `imx_clk_hw_frac_pll`, `imx_clk_hw_sscg_pll`.
- Integration role: registers PLLs, fixed factors, mux/divider/gate/composite roots, then exposes them with `of_clk_add_hw_provider()` and registers UART clocks for downstream drivers.
- Risks/study notes: very table-driven and offset-heavy, so wrong selector ordering or register offsets silently miswire clocks; DRAM clocks are explicitly firmware-managed and special-cased; driver intentionally suppresses rebind because teardown is unsafe; `module_param(mcore_booted, ...)` appears only declared here.

## `sources/bpf-next/drivers/clk/imx/clk-imx8qm-rsrc.c`
- Purpose: static whitelist of SCU resource IDs relevant to i.MX8QM clock exposure.
- Important symbols: sorted `imx8qm_clk_scu_rsrc_table[]` and exported descriptor `imx_clk_scu_rsrc_imx8qm`.
- Dependencies: SCU resource constants from `dt-bindings/firmware/imx/rsrc.h` and the table wrapper type from `clk-scu.h`.
- Integration role: consumed by SCU clock code to validate/resource-filter which firmware clocks Linux should instantiate.
- Risks/study notes: comment requires ascending sort; correctness depends on that because lookup in `clk-scu.c` uses `bsearch()`.

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp-lpcg.c`
- Purpose: LPCG gate-clock driver for i.MX8QXP subsystems, supporting both legacy hardcoded subsystem layouts and newer DT-described bindings.
- Important symbols: descriptor structs `imx8qxp_lpcg_data` and `imx8qxp_ss_lpcg`; per-subsystem tables for ADMA/CONN/LSIO; `imx_lpcg_parse_clks_from_dt()` and `imx8qxp_lpcg_clk_probe()`.
- Dependencies: `clk-scu.h`, local offset header `clk-imx8qxp-lpcg.h`, runtime PM, `imx_clk_lpcg_scu[_dev]()` from `clk-lpcg-scu.c`, and `dt-bindings/clock/imx8-clock.h`.
- Integration role: maps LPCG MMIO, creates up to 8 outputs per DT LPCG block or a larger onecell array for subsystem variants, then registers a clock provider.
- Risks/study notes: explicit warning says `devm_platform_ioremap_resource()` breaks overlapping subsystem mappings; DT path indexes clocks by `bit_offset/4`; visible likely-anomaly in `imx8qxp_lpcg_conn[]` where `IMX_CONN_LPCG_ENET1_IPG_CLK` uses parent `"enet0_ipg_s_clk"`.

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp-lpcg.h`
- Purpose: register-offset catalog for LPCG blocks in LSIO, Connectivity, and ADMA subsystems.
- Important symbols: macros like `LSIO_PWM_0_LPCG`, `CONN_USDHC_0_LPCG`, `ADMA_LPUART_0_LPCG`, etc., all encoding large block offsets.
- Dependencies: included by `clk-imx8qxp-lpcg.c`; no code or runtime behavior itself.
- Integration role: centralizes MMIO offsets so subsystem clock tables can remain declarative.
- Risks/study notes: pure ABI/config data; any offset mistake propagates directly into wrong register programming.

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp-rsrc.c`
- Purpose: static SCU resource whitelist for i.MX8QXP.
- Important symbols: sorted `imx8qxp_clk_scu_rsrc_table[]` and exported `imx_clk_scu_rsrc_imx8qxp`.
- Dependencies: `rsrc.h` and `clk-scu.h`.
- Integration role: used by SCU clock init to decide which resource-backed clocks are valid on this SoC variant.
- Risks/study notes: same sorting requirement as the i.MX8QM table because `clk-scu.c` uses binary search.

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp.c`
- Purpose: top-level SCU-backed clock registration for i.MX8QXP/i.MX8QM/i.MX8DXL families.
- Important symbols: many small parent arrays (`dc0_sels`, `hdmi_sels`, `mipi*_sels`, etc.), `clk_on_imx8dxl()`, and `imx8qxp_clk_probe()` which bulk-registers SCU clocks, muxes, dividers, and GPR gates.
- Dependencies: `clk-scu.h`, SCU resource IDs, `imx_clk_scu_init()`, `imx_clk_scu()`, `imx_clk_scu2()`, `imx_clk_divider_gpr_scu()`, `imx_clk_mux_gpr_scu()`, `imx_clk_gate_gpr_scu()`.
- Integration role: converts SCU firmware resources into named Linux clocks and publishes them via `of_clk_add_hw_provider(imx_scu_of_clk_src_get, imx_scu_clks)`.
- Risks/study notes: behavior is partly SoC-variant-gated by DT compatible and resource tables; many clocks are firmware-controlled rather than MMIO-controlled, so failures surface as SCU RPC/control issues instead of local register bugs.

## `sources/bpf-next/drivers/clk/imx/clk-imx8ulp-sim-lpav.c`
- Purpose: LPAV SIM driver for i.MX8ULP HiFi clock gates, plus shared regmap/lock infrastructure for related reset and mux child devices.
- Important symbols: `clk_imx8ulp_sim_lpav_data`, `clk_imx8ulp_sim_lpav_gate`, `gates[]`, custom regmap lock callbacks, and `devm_auxiliary_device_create(..., "reset", ...)`.
- Dependencies: `imx8ulp-clock.h`, auxiliary bus, regmap, gate registration by parent-data, DT population for child devices.
- Integration role: registers three gate clocks (`hifi_core`, `hifi_pbclk`, `hifi_plat`), exports them as a onecell provider, creates a reset auxiliary device, then populates child mux/reset devices.
- Risks/study notes: lock is intentionally shared across direct gate writes and regmap users; only `SYSCTRL0` bit positions are manipulated here, so other SIM functionality lives in children not shown.

## `sources/bpf-next/drivers/clk/imx/clk-imx8ulp.c`
- Purpose: large i.MX8ULP clock driver covering CGC1/CGC2 PLL domains and PCC3/4/5 peripheral clock/reset domains.
- Important symbols: parent selector tables (`pll_pre_sels`, `pcc*_periph_*_sels`, `hifi_sels`, etc.), reset helper `pcc_reset_dev`, reset arrays `pcc3_resets/pcc4_resets/pcc5_resets`, and per-compatible init functions.
- Dependencies: `clk.h`, `imx_ccm_lock`, many helper constructors (`imx_clk_hw_pllv4`, `imx_clk_hw_pfdv2`, `imx8ulp_clk_hw_composite`, gate/divider helpers), reset-controller framework, DT compatibles selecting init function pointers.
- Integration role: each block registers its own onecell provider; PCC blocks also register reset controllers sharing the clock MMIO lock.
- Risks/study notes: extremely offset-dense; reset semantics are active-low in register bit `PCC_SW_RST`; `imx_register_uart_clocks()` is only called from PCC3; several clocks are marked critical or NOCACHE, indicating boot/runtime sensitivity.

## `sources/bpf-next/drivers/clk/imx/clk-imx93.c`
- Purpose: i.MX93/i.MX91 CCM driver built from declarative root-clock and CCGR tables plus a few special PLL/CPU clocks.
- Important symbols: `root_array[]`, `ccgr_array[]`, platform flags `PLAT_IMX93`/`PLAT_IMX91`, shared gate counters for multi-output CCGRs, and `imx93_clocks_probe()`.
- Dependencies: `imx93-clock.h`, local `clk.h` helpers such as `imx93_clk_composite_flags()`, `imx93_clk_gate()`, `imx_clk_fracn_gppll[_integer]()`, DT anatop node `"fsl,imx93-anatop"`.
- Integration role: maps anatop and CCM, instantiates PLLs/fixed PFD outputs, then iterates tables to register SoC-specific roots and gates before exporting a onecell provider.
- Risks/study notes: same offsets reused for IMX91/IMX93 with platform masks, so table correctness matters; several shared gates (`sai*`, `pdm`, `spdif`, `mu*_b`) rely on shared refcounts; `mcore_booted` parameter is declared but unused in this file.

## `sources/bpf-next/drivers/clk/imx/clk-imx95-blk-ctl.c`
- Purpose: generic block-control clock driver for multiple i.MX94/i.MX95 CSR-style blocks, supporting gate/divider/mux registration from per-block data tables.
- Important symbols: `imx95_blk_ctl`, `imx95_blk_ctl_clk_dev_data`, `imx95_blk_ctl_dev_data`, data tables for VPU/CAM/LVDS/DISPMIX/NETCMIX/HSIO, and `imx95_bc_probe()`.
- Dependencies: dt-bindings for i.MX94/95 clock IDs, runtime PM, plain CCF `clk_hw_register_{gate,divider,mux}`, APB parent clock from `devm_clk_get(dev, NULL)`.
- Integration role: common probe reads block-specific match data, enables APB access clock, optionally enables runtime PM, registers child clocks, publishes them, then populates OF children.
- Risks/study notes: suspend/resume only saves/restores one register at `clk_reg_offset`, so the implementation assumes all relevant state is in that register; cleanup unregisters clocks but does not explicitly unwind already-enabled APB/runtime PM paths on every early-return path.

## `sources/bpf-next/drivers/clk/imx/clk-imxrt1050.c`
- Purpose: i.MXRT1050 CCM/anatop clock driver wiring core PLLs, PFDs, muxes, dividers, and a small set of gated peripheral clocks.
- Important symbols: selector tables (`pll_ref_sels`, `pre_periph_sels`, `lcdif_sels`, etc.) and single probe `imxrt1050_clocks_probe()`.
- Dependencies: `imxrt1050-clock.h`, local `clk.h` helpers for PLLv3/PFD/gates, anatop DT node `"fsl,imxrt-anatop"`, CCF onecell provider.
- Integration role: registers oscillator input, PLL1/2/3/5, PFD outputs, key bus clocks (`arm_podf`, `ahb`, `ipg`, `per`), then selected consumer gates like USDHC, LPUART1, LCDIF, DMA.
- Risks/study notes: visibly incomplete placeholder parent `"todo"` in `periph_sels[]`; small device subset only, so this is not a full chip clock inventory; correctness is highly tied to hardcoded bitfields and register offsets.

## `sources/bpf-next/drivers/clk/imx/clk-lpcg-scu.c`
- Purpose: implementation of SCU LPCG gate clocks with erratum-aware write sequencing and simple suspend/resume state save.
- Important symbols: `clk_lpcg_scu`, global `imx_lpcg_scu_lock`, erratum helper `lpcg_e10858_writel()`, `__imx_clk_lpcg_scu()`, and PM ops `imx_clk_lpcg_scu_pm_ops`.
- Dependencies: `clk-scu.h`, CCF, time helpers (`ndelay`, `HZ_PER_MHZ`), MMIO register semantics where each clock uses a 2-bit gate field.
- Integration role: backend used by the i.MX8QXP LPCG driver to instantiate actual gate clocks from table/DT descriptions.
- Risks/study notes: enable/disable logic depends on hardware rate to decide delay strategy; suspend/resume skips clocks whose name starts with `"hdmi_lpcg"`; `dev_set_drvdata(dev, clk)` in constructor means one device can only carry one `clk_lpcg_scu` state object cleanly.

## `sources/bpf-next/drivers/clk/imx/clk-pfd.c`
- Purpose: original i.MX PFD clock implementation for PFD blocks that use SET/CLR shadow registers and a 6-bit fractional field.
- Important symbols: `clk_pfd`, `clk_pfd_enable/disable`, `clk_pfd_recalc_rate`, `clk_pfd_determine_rate`, `imx_clk_hw_pfd()`.
- Dependencies: CCF plus MMIO conventions where each register contains four PFDs and their gate bits/fractions are packed per 8-bit lane.
- Integration role: reusable helper used by SoC clock drivers such as i.MXRT1050 to expose PFD outputs as normal clocks.
- Risks/study notes: valid fraction range is clamped to 12..35; enable state is inverted relative to gate bit; no explicit locking, so concurrency expectations come from caller/hardware semantics.

## `sources/bpf-next/drivers/clk/imx/clk-pfdv2.c`
- Purpose: second-generation PFD helper with separate valid-bit polling and spinlock-protected updates.
- Important symbols: `clk_pfdv2`, global `pfd_lock`, `clk_pfdv2_wait()`, `clk_pfdv2_set_rate()`, `imx_clk_hw_pfdv2()`.
- Dependencies: `clk.h`, `readl_poll_timeout`, PFDv2 register format with per-lane gate/valid/fraction bits.
- Integration role: reusable backend for SoCs like i.MX8ULP CGC PLL domains.
- Risks/study notes: `set_rate()` force-disables HW-enabled-but-SW-untracked PFDs before reprogramming; `determine_rate()` considers only three parent-rate candidates including hardcoded 480/528 MHz, which is deliberate but restrictive.

## `sources/bpf-next/drivers/clk/imx/clk-pll14xx.c`
- Purpose: shared driver for i.MX14xx-style PLLs, covering integer 1416x and fractional 1443x variants.
- Important symbols: register masks (`GNRL_CTL`, `DIV_CTL0/1`, `LOCK_STATUS`, etc.), rate tables `imx_pll1416x_tbl`/`imx_pll1443x_tbl`, helpers `imx_pll14xx_calc_settings()`, `clk_pll1416x_set_rate()`, `clk_pll1443x_set_rate()`.
- Dependencies: `clk.h`, bitfield helpers, polling for lock, exported config structs `imx_1443x_pll`, `imx_1443x_dram_pll`, `imx_1416x_pll`.
- Integration role: generic PLL constructor `imx_dev_clk_hw_pll14xx()` used by SoC clock drivers to instantiate programmable PLLs with optional static rate tables and special flags.
- Risks/study notes: rate calculation mixes table lookups, glitch-free `kdiv` updates, and brute-force search; bypass/reset sequencing is hardware-specific and timing-sensitive; unsupported requested rates on 1416x are rejected rather than approximated.

## `sources/bpf-next/drivers/clk/imx/clk-pllv1.c`
- Purpose: legacy PLLv1 read-only rate calculator for older i.MX generations.
- Important symbols: `clk_pllv1`, helpers `is_imx1_pllv1()`/`is_imx21_pllv1()`/`is_imx27_pllv1()`, sign handling for `mfn`, and `imx_clk_hw_pllv1()`.
- Dependencies: `clk.h`, CCF, a single packed PLL register format with `mfi/mfn/mfd/pd`.
- Integration role: provides only `recalc_rate`; no prepare/set-rate path is implemented.
- Risks/study notes: sign interpretation for `mfn` varies by SoC type and is easy to get wrong; macro `to_clk_pllv1` uses `container_of(..., clk)` while struct member is `hw`, which is a visible code smell worth checking against build context/macros.

## `sources/bpf-next/drivers/clk/imx/clk-pllv2.c`
- Purpose: programmable PLLv2 implementation used on MX5-era hardware with explicit MFN/MFD/OP registers and lock polling.
- Important symbols: register/bit defines for `MXC_PLL_DP_*`, rate helpers `__clk_pllv2_recalc_rate()` and `__clk_pllv2_set_rate()`, and lifecycle ops `prepare/unprepare`.
- Dependencies: raw MMIO access, `asm/div64.h`, CCF.
- Integration role: reusable PLL helper that supports rate recalculation, rate rounding, programming, and lock wait.
- Risks/study notes: `__clk_pllv2_set_rate()` fixes `mfd` to `999999`, so precision policy is hardcoded; lock timeout is only 1 ms total; code uses older `__raw_readl/__raw_writel` style.

## `sources/bpf-next/drivers/clk/imx/clk-pllv3.c`
- Purpose: broad PLLv3 family helper supporting multiple subtypes: SYS, USB, AV, ENET, VF610, and IMX7-specific variants.
- Important symbols: subtype-dependent ops tables (`clk_pllv3_ops`, `_sys_ops`, `_av_ops`, `_vf610_ops`, `_enet_ops`), struct `clk_pllv3`, and constructor `imx_clk_hw_pllv3()`.
- Dependencies: polling for lock, numerator/denominator registers, subtype-specific power bits and offset differences, exported symbol `imx_clk_hw_pllv3`.
- Integration role: central PLL backend used by several i.MX SoC clock drivers, including RT and ULP families shown elsewhere.
- Risks/study notes: subtype switch in constructor is the key study point; rate models differ substantially across subtypes, especially fractional AV/VF610 cases; ENET subtype returns fixed reference rates rather than reading multiplier state.

## `sources/bpf-next/drivers/clk/imx/clk-pllv4.c`
- Purpose: PLLv4 helper for newer fractional PLLs, including i.MX8ULP-specific register layout and optional multiplier-range mode.
- Important symbols: `clk_pllv4`, valid multiplier table/range, `clk_pllv4_determine_rate()`, `clk_pllv4_set_rate()`, constructor `imx_clk_hw_pllv4()`.
- Dependencies: `clk.h`, polling on `PLL_VLD`, subtype-dependent register offsets (`IMX8ULP_PLL_*_OFFSET`).
- Integration role: backend used by i.MX8ULP CGC clock driver for SPLL/PLL4 programming.
- Risks/study notes: determine/set logic rejects cases where numerator would be `>= denominator`, falling back to integer-only rounding; `use_mult_range` changes validation semantics from discrete table to continuous range.

## `sources/bpf-next/drivers/clk/imx/clk-scu.c`
- Purpose: core infrastructure for SCU firmware-managed clocks on i.MX8 SCFW platforms, including RPC-backed clock ops, pseudo-devices, power-domain attach, and GPR-based clocks.
- Important symbols: global SCU state (`ccm_ipc_handle`, `pd_np`, `rsrc_table`, `imx_scu_clks[]`), structs `clk_scu`/`clk_gpr_scu`/`imx_scu_clk_node`, RPC message structs, `imx_clk_scu_init()`, `imx_clk_scu_alloc_dev()`, `__imx_clk_scu()`, `__imx_clk_gpr_scu()`.
- Dependencies: SCFW IPC APIs (`imx_scu_call_rpc`, `imx_sc_misc_*`, `imx_sc_rm_is_resource_owned`), runtime PM/genpd, `arm_smccc` for CPU frequency changes through ATF, Linux clock framework.
- Integration role: foundational layer used by `clk-imx8qxp.c`, resource tables, and LPCG/GPR helpers to expose firmware clocks as CCF clocks and providers.
- Risks/study notes: lookup/filter behavior depends on sorted resource tables and ownership checks; comments note clock state may disappear when power domains go off, hence `CLK_GET_RATE_NOCACHE`; `imx_clk_scu_unregister()` frees list entries even though nodes may have been allocated in different paths, so lifecycle is subtle.

## `sources/bpf-next/drivers/clk/imx/clk-scu.h`
- Purpose: public interface for SCU clock helpers and resource tables.
- Important symbols: `struct imx_clk_scu_rsrc_table`, flag bits `IMX_SCU_GPR_CLK_GATE/DIV/MUX`, externs for resource tables and PM ops, inline wrappers `imx_clk_scu()`, `imx_clk_scu2()`, `imx_clk_lpcg_scu[_dev]()`, `imx_clk_gate/divider/mux_gpr_scu()`.
- Dependencies: firmware SCI headers and OF.
- Integration role: small facade layer that hides the lower-level constructor names from SoC drivers.
- Risks/study notes: API is thin and mostly naming/argument packaging; the `num` field in `imx_clk_scu_rsrc_table` is `u8`, which is fine for current visible tables but intentionally small.

## `sources/bpf-next/drivers/clk/imx/clk-sscg-pll.c`
- Purpose: SSCG PLL implementation for i.MX8M-style PLLs with multi-stage divider search and bypass modes.
- Important symbols: `clk_sscg_pll_setup`, `clk_sscg_pll`, large search helpers (`clk_sscg_divr1_lookup`, `clk_sscg_divf1_lookup`, `clk_sscg_divr2_lookup`, etc.), `clk_sscg_pll_determine_rate()`, and constructor `imx_clk_hw_sscg_pll()`.
- Dependencies: `clk.h`, bitfield helpers, polling on lock, hardware-specific constraints for reference/VCO/output frequency windows.
- Integration role: generic backend used by SoC drivers such as `clk-imx8mq.c` for SYS3/DRAM/VIDEO2 PLL-style outputs.
- Risks/study notes: determine-rate is search-based and can choose among `PLL_BYPASS2`, `PLL_BYPASS1`, or full PLL mode; the search keeps best error in `fout_error`, so approximation behavior matters for consumers expecting exact rates; rate math is the main study target here.
