## `sources/bpf-next/drivers/clk/meson/c3-peripherals.c`
- Purpose: defines the Amlogic C3 peripheral clock controller as a large static clock tree rooted in MMIO registers, then exports it through `meson_clkc_mmio_probe` under `compatible = "amlogic,c3-peripherals-clkc"`.
- Important symbols/config: register offsets for RTC/system/AXI/peripheral domains; helper macros `C3_COMP_SEL`, `C3_COMP_DIV`, `C3_COMP_GATE`, `C3_SYS_PCLK`, `C3_AXI_PCLK`; composite trees for RTC 32K, generic clock, PWM A-N, SPICC, SPIFC, SD/eMMC, Ethernet, VOUT, codec, ISP/NNA/GE2D/VAPB; final ID map `c3_peripherals_hw_clks[]`.
- Dependencies: generic Meson helpers from `clk-regmap.h`, `clk-dualdiv.h`, `meson-clkc-utils.h`, plus clock IDs from `amlogic,c3-peripherals-clkc.h`. Most clocks are described as mux/div/gate chains using common clock framework ops.
- Integration role: this is the SoC-specific wiring layer that binds firmware parent names like `oscin`, `sysclk`, `fix`, `gp0`, `gp1`, `hifi`, `fdiv*` into the public peripheral clock IDs consumed by DT clients and other drivers.
- Risks: several comments mark hardware-management hazards: `sys_mmc_pclk` should not be touched in Linux, `sys_gic` is forced critical because the GIC driver does not manage it, and `c3_fclk_25m_div` notes broken divider semantics. Many gates are marked critical because disabling them can break CPU, interrupt, NIC, or DDR access paths.
- Study notes: the file follows a repeated Meson pattern of “parent select -> divider -> gate”, then flattens everything into a single `CLKID_*` lookup table. The RTC and generic-clock blocks are the most reusable examples of custom parent tables and nontrivial derived clocks.

## `sources/bpf-next/drivers/clk/meson/c3-pll.c`
- Purpose: describes the C3 PLL/derived fixed-clock controller and registers it as `compatible = "amlogic,c3-pll-clkc"`.
- Important symbols/config: fixed divided outputs from `fix` (`c3_fclk_50m`, `c3_fclk_div2`, `c3_fclk_div2p5`, `c3_fclk_div3`, `c3_fclk_div4`, `c3_fclk_div5`, `c3_fclk_div7`); programmable PLLs `c3_gp0_pll_dco/gp0_pll`, `c3_hifi_pll_dco/hifi_pll`, `c3_mclk_pll_dco/mclk_pll_od/mclk_pll`; audio-style mux/div/gate outputs `mclk0` and `mclk1`; ID table `c3_pll_hw_clks[]`.
- Dependencies: relies on the generic PLL engine in `clk-pll.h` and regmap div/gate ops in `clk-regmap.h`; uses DT clock IDs from `amlogic,c3-pll-clkc.h`.
- Integration role: provides core frequency sources used by the peripheral driver through firmware parent names like `fix`, `gp0_pll`, `hifi_pll`, and `mclk*`.
- Risks: divider tables encode hardware quirks explicitly, e.g. GP0 OD supports only up to `/32`, and `mclk_pll` treats both register values `0` and `1` as divide-by-1. PLL bring-up depends on hard-coded init sequences, so wrong values or ordering would misprogram silicon rather than fail safely.
- Study notes: this file is mostly a declarative consumer of the reusable PLL framework. Compare it with `g12a.c` to see the same `meson_clk_pll_data` machinery reused across SoCs.

## `sources/bpf-next/drivers/clk/meson/clk-cpu-dyndiv.c`
- Purpose: implements a Meson-specific dynamic CPU divider clock op set that safely updates CPU divider fields using a dedicated “dynamic enable” bit.
- Important symbols/config: `meson_clk_cpu_dyndiv_recalc_rate`, `meson_clk_cpu_dyndiv_determine_rate`, `meson_clk_cpu_dyndiv_set_rate`, exported ops `meson_clk_cpu_dyndiv_ops`.
- Dependencies: uses `clk_regmap`, `meson_parm_read/write`, CCF divider helpers (`divider_recalc_rate`, `divider_determine_rate`, `divider_get_val`), and raw `regmap_update_bits`.
- Integration role: this is a reusable primitive used by SoC clock drivers such as `g12a.c` for DVFS-capable CPU clock branches where register sequencing matters.
- Risks: `set_rate` intentionally writes `dyn=1` before changing the divider and clears it via the combined masked write; callers that bypass this op and poke registers directly would miss the required hardware sequence.
- Study notes: unlike generic divider ops, this one couples two bitfields (`div` and `dyn`) into one rate transition. That is the only special behavior; rate math itself is standard divider logic.

## `sources/bpf-next/drivers/clk/meson/clk-cpu-dyndiv.h`
- Purpose: declares the data contract for the dynamic CPU divider implementation.
- Important symbols/config: `struct meson_clk_cpu_dyndiv_data` contains two `struct parm` fields, `div` and `dyn`; `extern const struct clk_ops meson_clk_cpu_dyndiv_ops`.
- Dependencies: pulls in `parm.h` and `linux/clk-provider.h`; it is a thin interface header for the `.c` implementation.
- Integration role: SoC clock description files embed this struct in `clk_regmap.data` when a clock needs divider updates guarded by a dynamic-enable bit.
- Risks: the API is intentionally minimal; incorrect `parm` descriptions in SoC code would silently target the wrong register bits.
- Study notes: this header matters mainly as a schema for declarative clock descriptors, not for standalone logic.

## `sources/bpf-next/drivers/clk/meson/clk-dualdiv.c`
- Purpose: implements the Meson “dual divider” clock type used for accurate low-frequency outputs such as 32.768 KHz clocks by alternating between two divider/count pairs.
- Important symbols/config: `struct meson_clk_dualdiv_data` accessor, internal rate helper `__dualdiv_param_to_rate`, table search `__dualdiv_get_setting`, ops `meson_clk_dualdiv_ops` and read-only `meson_clk_dualdiv_ro_ops`.
- Dependencies: uses `clk_regmap`, `meson_parm_read/write`, and a settings table supplied by SoC drivers. Rate selection is table-driven rather than fully synthesized.
- Integration role: shared engine for RTC/CEC-style clocks; visible consumers in this prompt are `c3-peripherals.c` and `g12a-aoclk.c`.
- Risks: if no table is provided, rate determination falls back to current hardware state and `set_rate` returns `-EINVAL`. The best-match search uses absolute error against a precomputed table, so supported rates are limited to what the SoC author encoded.
- Study notes: hardware exposes `n1/n2/m1/m2/dual`; software translates that to either simple division or weighted alternation. The pattern is unusual enough to merit separate study from ordinary mux/div/gate clocks.

## `sources/bpf-next/drivers/clk/meson/clk-dualdiv.h`
- Purpose: declares the parameter table and register description format for the dual-divider clock type.
- Important symbols/config: `struct meson_clk_dualdiv_param` stores `n1/n2/m1/m2/dual`; `struct meson_clk_dualdiv_data` stores five `parm` fields plus a pointer to a parameter table; exported ops declarations.
- Dependencies: depends on `parm.h` and CCF types.
- Integration role: SoC drivers populate this struct to describe RTC/CEC dual-divider hardware without embedding logic locally.
- Risks: the interface assumes prevalidated tables and no bounds checking beyond what the core implementation does.
- Study notes: the separation between register layout (`meson_clk_dualdiv_data`) and legal synthesized rates (`meson_clk_dualdiv_param[]`) is key to understanding how the engine works.

## `sources/bpf-next/drivers/clk/meson/clk-mpll.c`
- Purpose: implements Meson MPLL clocks, which derive output rate from an integer divider `n2` plus a fractional SDM term.
- Important symbols/config: math helpers `rate_from_params` and `params_from_rate`; CCF ops `mpll_recalc_rate`, `mpll_determine_rate`, `mpll_set_rate`, `mpll_init`; exported `meson_clk_mpll_ops` and `_ro_ops`.
- Dependencies: uses `clk_regmap`, `meson_parm_read/write`, `regmap_multi_reg_write`, and flags declared in `clk-mpll.h`.
- Integration role: reusable shared implementation for SoC files like `g12a.c`, where each MPLL instance contributes custom bitfield locations and optional init sequences.
- Risks: valid `n2` is clamped to `[4, 511]`; out-of-range requests are approximated rather than rejected in parameter synthesis. `mpll_init` also unconditionally enables SDM and optionally spread spectrum/misc bits, so initialization has side effects beyond simple registration.
- Study notes: the rate formula is explicit in the file comment and code. This clock type is more specialized than the generic PLL path because it manages fractional division rather than multiplier-based synthesis.

## `sources/bpf-next/drivers/clk/meson/clk-mpll.h`
- Purpose: declares MPLL descriptor data and feature flags.
- Important symbols/config: `struct meson_clk_mpll_data` includes `sdm`, `sdm_en`, `n2`, optional `ssen`, optional `misc`, init register list/count, and `flags`; flags are `CLK_MESON_MPLL_ROUND_CLOSEST` and `CLK_MESON_MPLL_SPREAD_SPECTRUM`.
- Dependencies: `parm.h`, `reg_sequence`, and CCF definitions.
- Integration role: SoC clock files instantiate one of these per MPLL channel and pair it with `meson_clk_mpll_ops`.
- Risks: wrong field descriptions would corrupt unrelated PLL control bits because the implementation writes several fields during init and rate changes.
- Study notes: this header is the declarative side of `clk-mpll.c`; it exposes exactly which control points the generic MPLL engine expects.

## `sources/bpf-next/drivers/clk/meson/clk-phase.c`
- Purpose: implements phase-setting clock ops for single-phase, synchronized tri-phase, and special bit-clock/word-select inversion clocks.
- Important symbols/config: helpers `phase_step`, `meson_clk_degrees_from_val`, `meson_clk_degrees_to_val`; ops `meson_clk_phase_ops`, `meson_clk_triphase_ops`, `meson_sclk_ws_inv_ops`; sync helpers run at init to mirror phase values across related fields.
- Dependencies: uses `clk_regmap`, `meson_parm_read/write`, and the struct layouts declared in `clk-phase.h`.
- Integration role: reusable support for audio-oriented clocks where phase control is exposed as a CCF phase API instead of rate control.
- Risks: degrees are quantized to `360 / 2^width`, and values rounding to 360 wrap back to 0. The triphase and sclk/ws implementations assume mirrored fields should always stay synchronized.
- Study notes: this file is orthogonal to rate generation; it adds phase semantics on top of regmap-backed fields. The sync-on-init behavior is the main nontrivial detail.

## `sources/bpf-next/drivers/clk/meson/clk-phase.h`
- Purpose: declares data layouts for the phase clock implementations.
- Important symbols/config: `struct meson_clk_phase_data`, `struct meson_clk_triphase_data`, `struct meson_sclk_ws_inv_data`, and exported ops declarations.
- Dependencies: `parm.h` and CCF types.
- Integration role: lets SoC/audio clock files describe which register fields hold phase and inversion state while reusing the common ops in `clk-phase.c`.
- Risks: these structs encode synchronization assumptions; using the wrong one for hardware would make init/set_phase write unintended companion fields.
- Study notes: the header is small but reveals the three supported hardware shapes: single field, replicated 3-field phase, and phase-plus-inverted-word-select.

## `sources/bpf-next/drivers/clk/meson/clk-pll.c`
- Purpose: provides the main reusable Meson PLL implementation for multiplier/divider/fraction-based PLLs, including enable/disable, lock polling, rate determination, and special PCIe behavior.
- Important symbols/config: rate conversion helpers `__pll_params_to_rate`, `__pll_params_with_frac`; table/range search via `meson_clk_get_pll_settings`; lifecycle ops `meson_clk_pll_init`, `meson_clk_pll_enable`, `meson_clk_pll_disable`, `meson_clk_pll_set_rate`; exported ops `meson_clk_pll_ops`, `_ro_ops`, and `meson_clk_pcie_pll_ops`.
- Dependencies: `clk_regmap`, `meson_parm_read/write`, `regmap_multi_reg_write`, delay helpers, and `struct meson_clk_pll_data` from `clk-pll.h`.
- Integration role: this is the generic engine behind SoC-specific PLL descriptors in `c3-pll.c` and `g12a.c`.
- Risks: several delicate behaviors are called out in code: `n == 0` yields invalid recalc, lock waits time out after about 100 ms, and failed `set_rate` retries the old rate via recursive re-entry, which the file itself labels a hack. Enable sequencing also branches on optional fields like `current_en` and `l_detect`, so descriptor completeness materially changes behavior.
- Study notes: the code supports two parameter-selection models, table-based and range-based. PCIe PLLs are special-cased because they need a fixed enable sequence and do not expose normal rate setting.

## `sources/bpf-next/drivers/clk/meson/clk-pll.h`
- Purpose: defines the descriptor schema for the generic PLL engine.
- Important symbols/config: `struct pll_params_table`, `struct pll_mult_range`, helper macro `PLL_PARAMS`, flags `CLK_MESON_PLL_ROUND_CLOSEST` and `CLK_MESON_PLL_NOINIT_ENABLED`, and `struct meson_clk_pll_data` with enable/m/n/frac/lock/reset/current-detect fields plus init table/range metadata.
- Dependencies: `parm.h`, `regmap.h`, and CCF types.
- Integration role: SoC-specific clock drivers describe each PLL instance with this struct and choose one of the exported ops from `clk-pll.c`.
- Risks: the descriptor supports many optional fields, so behavior depends heavily on which `parm`s are “applicable”; partial or incorrect descriptions can alter enable sequencing or rate math.
- Study notes: this header is the key reference when reading SoC PLL descriptors, since every `reg_off/shift/width` triplet maps directly into the generic engine.

## `sources/bpf-next/drivers/clk/meson/clk-regmap.c`
- Purpose: implements common regmap-backed gate, divider, and mux clock ops plus a lazy `clk_regmap_init()` that discovers the backing regmap from either the owning device or a parent syscon node.
- Important symbols/config: `clk_regmap_init`, gate helpers `clk_regmap_gate_*`, divider helpers `clk_regmap_div_*`, mux helpers `clk_regmap_mux_*`, and exported ops for read-write and read-only variants.
- Dependencies: Linux regmap/syscon/device-tree APIs, plus the data layout helpers from `clk-regmap.h`.
- Integration role: this is the foundational transport layer used by nearly every SoC clock node in the prompt; SoC files mostly supply register metadata and reuse these ops.
- Risks: `clk_regmap_init()` contains an explicit FIXME because it couples controller discovery to clock type. Gate logic supports `CLK_GATE_SET_TO_DISABLE`, and divider/mux ops silently depend on correct masks/tables; malformed descriptors produce wrong hardware access rather than strong validation.
- Study notes: the pattern is intentionally declarative: once a `clk_regmap` has `map` and type-specific `data`, the generic ops do the rest. This file is the best starting point for understanding how the larger SoC clock files stay mostly data-driven.

## `sources/bpf-next/drivers/clk/meson/clk-regmap.h`
- Purpose: defines the generic regmap-backed clock container and the per-type metadata structs for gates, dividers, and muxes.
- Important symbols/config: `struct clk_regmap`, `to_clk_regmap()`, `struct clk_regmap_gate_data`, `struct clk_regmap_div_data`, `struct clk_regmap_mux_data`, plus type-safe accessors and exported ops declarations.
- Dependencies: CCF, `regmap`, and `device` APIs.
- Integration role: nearly all Meson clock descriptors in these files are instances of `struct clk_regmap` with one of these metadata blocks in `.data`.
- Risks: comments note which standard CCF flags are honored and which “HIWORD_MASK” flags are ignored, which matters when porting descriptors from other clock implementations.
- Study notes: this header is the schema behind the project’s declarative style. Understanding these three metadata structs makes the big SoC files much easier to read.

## `sources/bpf-next/drivers/clk/meson/g12a-aoclk.c`
- Purpose: defines the G12A always-on clock controller and reset mapping for the AO domain, exposed via `meson_aoclkc_probe` and `compatible = "amlogic,meson-g12a-aoclkc"`.
- Important symbols/config: AO register offsets; AO peripheral gate macros `G12A_AO_PCLK`; dual-divider based 32K and CEC subtrees; RTC source mux `g12a_ao_cts_rtc_oscin`; AO SAR ADC mux/div/gate; reset bit array `g12a_ao_reset`; published clock table `g12a_ao_hw_clks`.
- Dependencies: `meson-aoclk.h`, `clk-regmap.h`, `clk-dualdiv.h`, DT clock/reset bindings for G12A AO.
- Integration role: provides the always-on companion clock provider distinct from the main EE domain controller in `g12a.c`, including both clocks and resets.
- Risks: many AO gates are marked `CLK_IGNORE_UNUSED` “for historic reasons,” which the comments explicitly question. The 32K and CEC clock generation logic depends on the same hard-coded dual-divider table used for low-power timing accuracy.
- Study notes: this file is a compact example of how the shared dual-divider machinery gets embedded into a SoC controller. It also shows how Meson AO drivers bundle reset-controller metadata alongside clock metadata.

## `sources/bpf-next/drivers/clk/meson/g12a.c`
- Purpose: the main clock controller driver for G12A/G12B/SM1, describing a very large SoC clock topology including PLLs, MPLLs, DVFS-safe CPU trees, storage, video, GPU, NNA, HDMI, DSI, and hundreds of peripheral gates.
- Important symbols/config: extensive HHI register map; SoC-specific PLL descriptors (`fixed`, `sys`, `sys1`, `gp0`, `gp1`, `hifi`, `pcie`, `hdmi`); CPU/cluster dynamic mux trees using `meson_clk_cpu_dyndiv_ops`; notifier-based DVFS coordination (`g12a_cpu_clk_dyn_notifier_cb`, `g12a_sys_pll_notifier_cb`, setup helpers); large per-SoC exported tables `g12a_hw_clks[]`, `g12b_hw_clks[]`, `sm1_hw_clks[]`; match table for `amlogic,g12a-clkc`, `amlogic,g12b-clkc`, and `amlogic,sm1-clkc`.
- Dependencies: shared clock primitives from `clk-mpll.h`, `clk-pll.h`, `clk-regmap.h`, `clk-cpu-dyndiv.h`, `vid-pll-div.h`, `vclk.h`, `meson-clkc-utils.h`, plus DT binding IDs. Probe path uses `meson_clkc_syscon_probe`.
- Integration role: this is the central SoC wiring layer for the main clock domain. It composes the reusable Meson clock types into complete public clock APIs and also installs runtime notifiers so PLL and CPU rate changes switch through safe parking paths.
- Risks: the file carries many hardware caveats in comments: numerous `CLK_IGNORE_UNUSED` and `CLK_IS_CRITICAL` workarounds, forced `/1` MIPI DSI divider behavior, HDMI PLL state needing `CLK_GET_RATE_NOCACHE`, and heavy dependence on bootloader/ROM-initialized clocks. DVFS safety relies on notifier ordering and manual `udelay(100)` gaps, so incorrect registration or unexpected call order would be high impact.
- Study notes: this file is best read in layers: shared source PLLs first, then CPU/DVFS trees, then major functional domains (storage, video, GPU, NNA), then simple EE gates. It is also the clearest example in this subset of how the generic Meson clock primitives are intended to be assembled into full SoC support.
