## `sources/bpf-next/drivers/clk/qcom/clk-alpha-pll.c`
- Implements the main Qualcomm Alpha PLL backend: per-family register layouts (`clk_alpha_pll_regs`), generic enable/disable/rate math, many family-specific configure/prepare/set_rate paths, post-divider helpers, and exported `clk_ops` tables plus `qcom_clk_alpha_pll_configure()` dispatch.
- Key symbols are `wait_for_pll()`, `alpha_pll_round_rate()`, `clk_alpha_pll_update_latch()`, family-specific helpers like `clk_trion_pll_configure()` / `clk_zonda_pll_set_rate()`, and the many `*_ops` exports. It depends on `regmap`, the common clock framework, and `common.h` helpers such as `qcom_pll_set_fsm_mode()`.
- Risks/study notes: this file is highly variant-driven, so correctness depends on matching `.regs`, `.flags`, and selected ops; `GET_PLL_TYPE()` only makes sense when `.regs` points into `clk_alpha_pll_regs`; several flows intentionally skip reconfiguration if bootloader left PLLs enabled; wait logic is mostly fixed-delay/poll loops; `zonda_pll_adjust_l_val()` has unusual visible arithmetic and is worth double-checking during review.

## `sources/bpf-next/drivers/clk/qcom/clk-alpha-pll.h`
- Declares the Alpha PLL family ABI: type enums, register-slot enums, `clk_alpha_pll` / `clk_alpha_pll_postdiv` / `alpha_pll_config`, exported ops, and configure helpers.
- Important configuration points are the alias-heavy type enum, `SUPPORTS_*` feature flags, `pll_vco` tables, and the large `alpha_pll_config` struct that carries all per-family register programming values.
- Study notes: aliases like `CLK_ALPHA_PLL_TYPE_LUCID = CLK_ALPHA_PLL_TYPE_TRION` are intentional compatibility shims; callers must pair the right ops with the right table/config model; `flags` is only `u8`, so feature growth is constrained.

## `sources/bpf-next/drivers/clk/qcom/clk-branch.c`
- Provides generic Qualcomm branch-clock gate implementations with halt polling, hardware clock gating awareness, and a memory-gated branch variant.
- Core flow is `clk_branch_toggle()` plus `clk_branch_wait()`, with two halt interpretations (`clk_branch_check_halt()` and `clk_branch2_check_halt()`), and exported ops like `clk_branch_ops`, `clk_branch2_ops`, and `clk_branch2_mem_ops`.
- Risks/study notes: halt semantics depend on `halt_check` encoding and can invert meaning; many helper reads do not surface errors beyond returning conservative results; disable paths are void and silently drop failures; voted clocks use delay-based behavior on disable.

## `sources/bpf-next/drivers/clk/qcom/clk-branch.h`
- Defines the data model for branch gates (`clk_branch`, `clk_mem_branch`) and the common CBCR bitfield helpers used across Qualcomm clock controllers.
- Important symbols are the `BRANCH_*` halt mode constants, CBCR bit macros, and inline helpers like `qcom_branch_set_force_mem_core()` / `qcom_branch_set_clk_en()`.
- Study notes: `halt_check` mixes enum-like values and flag bits in one field; helpers operate directly on `halt_reg`, so SoC drivers must ensure that register really is the CBCR-style block.

## `sources/bpf-next/drivers/clk/qcom/clk-cbf-8996.c`
- Platform driver for the MSM8996 CPU Bus Fabric clock: sets up one Alpha PLL, a fixed `/2` postdiv, a parent-select mux, and optional interconnect clock registration.
- Key pieces are `cbfpll_config`, `cbf_pll` using `CLK_ALPHA_PLL_TYPE_HUAYRA_APSS` with `clk_alpha_pll_hwfsm_ops`, `clk_cbf_8996_mux_determine_rate()` with the 600 MHz threshold, and the notifier that forces PLL/2 during downward transitions across that threshold.
- Risks/study notes: probe mutates global static state for the `msm8996pro` compatible (`post_div_val`, `div`), so the design assumes a single instance; early init sequencing is hardcoded with raw register writes and `udelay()`; ICC registration is optional and changes integration behavior under `CONFIG_INTERCONNECT`.

## `sources/bpf-next/drivers/clk/qcom/clk-cpu-8996.c`
- Implements the MSM8996 APCC CPU clock topology for power/perf clusters, including primary PLLs, alternate PLLs, SMUX/PMUX routing, low-rate PLL/2 operation, and ACD initialization.
- Important symbols are the custom primary/alternate PLL register maps, `hfpll_config` / `altpll_config`, `clk_cpu_8996_pmux_*` ops, the 600 MHz `DIV_2_THRESHOLD`, and `qcom_cpu_clk_msm8996_acd_init()` which writes Kryo L2 indirect registers and SSSCTL.
- Risks/study notes: correctness depends on notifier ordering during rate changes; alternate PLLs are explicitly prepared/enabled as escape parents; ACD init is cluster-affinity-sensitive and guarded only by a local spinlock; notifier registration return values are not checked in `qcom_cpu_clk_msm8996_register_clks()`.

## `sources/bpf-next/drivers/clk/qcom/clk-hfpll.c`
- Backend for older integer-mode HFPLLs, handling one-time init, enable/disable sequencing, integer rate selection, and lock validation.
- Core logic lives in `__clk_hfpll_init_once()`, `__clk_hfpll_enable()`, `clk_hfpll_set_rate()`, `clk_hfpll_init()`, and the exported `clk_ops_hfpll`; all behavior is parameterized by `struct hfpll_data`.
- Risks/study notes: `set_rate()` explicitly assumes no active downstream dependency; `init_done` caches programming and will not re-read hardware after firmware changes; lock handling is a busy wait with a long timeout or fixed delay fallback.

## `sources/bpf-next/drivers/clk/qcom/clk-hfpll.h`
- Declares the per-HFPLL register/range description (`hfpll_data`) and runtime wrapper (`clk_hfpll`) with embedded spinlock.
- Important configuration is the register layout, optional VCO selection mask, default `l_val`, droop/config/user values, and min/max rate bounds.
- Study notes: this header encodes policy in data rather than variant-specific code; callers must supply accurate `low_vco_max_rate`, inversion semantics are not abstracted here, and `init_done` is stateful per instance.

## `sources/bpf-next/drivers/clk/qcom/clk-krait.c`
- Supplies Krait-specific mux and divider ops using L2 indirect registers instead of regmap, including a documented APQ/IPQ8064 mux erratum workaround.
- Key functions are `__krait_mux_set_sel()`, `krait_mux_set_parent()`, and the div2-only `krait_div2_*` helpers; exported ops are `krait_mux_clk_ops` and `krait_div2_clk_ops`.
- Risks/study notes: mux writes are skipped while the CPU clock is off and only cached in software state; divider programming effectively only supports the divide-by-2 path even though hardware encodes more divisors; there is no explicit error handling around the indirect accessor calls.

## `sources/bpf-next/drivers/clk/qcom/clk-krait.h`
- Defines Krait mux/divider clock structs and exported ops for drivers that work directly with `clk_hw` rather than `clk_regmap`.
- Important fields include mux parent maps, mirrored low-power-level (`lpl`) behavior, deferred reparenting state, erratum flagging, and the simple divider geometry.
- Study notes: several mux fields (`safe_sel`, `old_index`, `reparent`, `clk_nb`) are pure contract/state fields not enforced by helpers here, so higher-level Krait drivers carry the policy burden.

## `sources/bpf-next/drivers/clk/qcom/clk-pll.c`
- Generic non-Alpha PLL backend supporting plain PLLs, vote-controlled children, and SR2 variants, plus simple configuration helpers.
- Important symbols are `clk_pll_enable()/disable()/set_rate()/recalc_rate()`, `find_freq()`, `wait_for_pll()`, `clk_pll_vote_ops`, `clk_pll_sr2_ops`, and the configure helpers that optionally enable FSM mode through `common.h`.
- Risks/study notes: table lookup is first-fit on ascending `freq_tbl`; live rate changes fully disable and re-enable the PLL; normal enable uses fixed lock delays while vote/SR2 paths poll status bits.

## `sources/bpf-next/drivers/clk/qcom/clk-pll.h`
- Header for the generic PLL backend: frequency table, instance description, config struct, and exported ops/configure APIs.
- Important fields are register offsets, optional post-divider geometry, status polling configuration, and `pll_config` masks/values for VCO, pre/post-div, M/N enable, and outputs.
- Study notes: the API is lean and expects the SoC driver to get table ordering and register semantics exactly right; there is no family dispatch layer like Alpha PLLs have.

## `sources/bpf-next/drivers/clk/qcom/clk-rcg.c`
- Implements the legacy Qualcomm NS/MD root clock generators, including banked glitch-free dynamic RCGs and special-purpose policy variants for bypass, pixel, escape, and LCC clocks.
- Core pieces are the NS/MD/prediv/MN encoding helpers, `configure_bank()` for dual-bank switching, `__clk_rcg_set_rate()`, and exported ops such as `clk_rcg_ops`, `clk_dyn_rcg_ops`, `clk_rcg_pixel_ops`, and `clk_rcg_lcc_ops`.
- Risks/study notes: many paths infer current parent/source from live registers; banked programming is subtle and depends on enabled state; special LCC handling exists to avoid a stuck glitch-free mux when software thinks the clock is off.

## `sources/bpf-next/drivers/clk/qcom/clk-rcg.h`
- Shared type definitions for legacy RCG, dynamic RCG, and modern `clk_rcg2`, plus frequency-table helper macros and DFS registration declarations.
- Important symbols are `freq_tbl`, `freq_multi_tbl`, `mn`, `pre_div`, `src_sel`, `clk_rcg`, `clk_dyn_rcg`, `clk_rcg2`, and `clk_rcg_dfs_data`.
- Study notes: `freq_tbl` and `freq_multi_tbl` back different op families and are stored through a union in `clk_rcg2`; macros like `F()` encode hardware-specific divider representation, not literal divide values.

## `sources/bpf-next/drivers/clk/qcom/clk-rcg2.c`
- Main backend for CMD_RCGR-style generators: parent switching, M/N/D math, floor/ceil policies, multi-config FM tables, GP synthesis, duty-cycle control, shared safe-source parking, DFS, and display/link-specialized ops.
- Key symbols include `update_config()`, `clk_rcg2_configure()`, `clk_rcg2_calc_mnd()`, the many exported ops tables (`clk_rcg2_ops`, `*_shared_*`, `clk_edp_pixel_ops`, `clk_gfx3d_ops`, `clk_dp_ops`), and DFS helpers `qcom_cc_register_rcg_dfs()` / `clk_rcg2_dfs_populate_freq_table()`.
- Risks/study notes: this is a high-complexity policy hub where the chosen ops must match the table type and hardware behavior; shared-RCG parking relies on cached `parked_cfg`; DFS tables are lazily built and assume parents are registered by the time `determine_rate()` runs; many display/link clocks use fixed approximation tables with tolerance windows.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-divider.c`
- Thin regmap-backed divider implementation wrapping common divider helpers for readable and read-only divider clocks.
- Important functions are `div_determine_rate()`, `div_set_rate()`, `div_recalc_rate()`, `div_ro_determine_rate()`, and the exported `clk_regmap_div_ops` / `clk_regmap_div_ro_ops`.
- Study notes: this is intentionally minimal and only models plain bitfield dividers; width/shift correctness is entirely delegated to the instantiating driver.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-divider.h`
- Declares the small `clk_regmap_div` wrapper used by the divider backend.
- Important fields are `reg`, `shift`, `width`, and embedded `clk_regmap`.
- Study notes: no lookup-table or flag support is present here, so drivers needing non-linear divisors must use another backend.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-mux-div.c`
- Implements a combined source mux plus half-integer divider block with RCGR-style update handshakes.
- Important symbols are `mux_div_set_src_div()`, `mux_div_determine_rate()`, `__mux_div_set_rate_and_parent()`, and exported `clk_regmap_mux_div_ops`; the algorithm searches parents and divisors to find the best achievable rate.
- Risks/study notes: software caches `src`/`div` after successful programming but does not resync if firmware changes hardware later; dirty-config detection only logs; rate search is brute-force and assumes the half-divider encoding matches `2/(div+1)` math.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-mux-div.h`
- Declares the combined mux/div clock structure and the shared `mux_div_set_src_div()` helper.
- Important fields are RCGR-relative geometry (`reg_offset`, source/div widths and shifts), cached `div`/`src`, `parent_map`, and optional `pclk`/notifier state for external coordination.
- Study notes: header comments mention PLL-notifier integration, but this file only defines the storage and helper contract; the policy must be supplied by the embedding driver.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-mux.c`
- Small regmap-backed mux implementation with optional parent-map translation and “closest parent” rate determination.
- Key functions are `mux_get_parent()`, `mux_set_parent()`, and exported `clk_regmap_mux_closest_ops`.
- Risks/study notes: `get_parent()` does not check `regmap_read()` errors and defaults to index 0 on unmapped values; this backend is only suitable for simple muxes without update/handshake requirements.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-mux.h`
- Declares the simple regmap mux wrapper used by the implementation above.
- Important fields are `reg`, `shift`, `width`, optional `parent_map`, and embedded `clk_regmap`.
- Study notes: because this wrapper has no handshake or cached state, it is best for passive selector fields rather than RCGR-like control blocks.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-phy-mux.c`
- Models a PHY/reference source selector as a clock whose enabled state means “using PHY source” and disabled means “parked on reference source”.
- Core logic is `phy_mux_is_enabled()`, `phy_mux_enable()`, `phy_mux_disable()`, and exported `clk_regmap_phy_mux_ops`.
- Risks/study notes: only two encodings are considered valid; unexpected values trigger `WARN_ON`; this is a semantic adapter, not a true gate, so enable/disable behavior is about source parking.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-phy-mux.h`
- Documents and declares the PHY mux wrapper used to integrate PHY pipe/symbol clock parking into normal clock enable sequencing.
- Important symbol is `struct clk_regmap_phy_mux { u32 reg; struct clk_regmap clkr; }`.
- Study notes: the long comment is the real contract here: “disabled” means switched to a safe reference source so that PHY/GDSC orderings remain valid.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap.c`
- Provides common regmap helper ops and managed registration for all regmap-backed clock types in this directory.
- Important functions are `clk_is_enabled_regmap()`, `clk_enable_regmap()`, `clk_disable_regmap()`, and `devm_clk_register_regmap()`, which auto-discovers a regmap from the device or its parent before registering the `clk_hw`.
- Risks/study notes: invert semantics depend entirely on `enable_is_inverted`; implicit parent-regmap lookup is convenient but can be wrong for multi-regmap devices if the driver does not set `rclk->regmap` explicitly.

## `sources/bpf-next/drivers/clk/qcom/clk-regmap.h`
- Minimal shared base type for regmap-backed clocks across the Qualcomm clock code.
- Important fields are the embedded `clk_hw`, `regmap`, enable register/mask, and `enable_is_inverted`; `to_clk_regmap()` is the key cast helper.
- Study notes: this is the common embedding point for most implementations here, but it deliberately provides no locking or sequencing policy, so each backend must supply its own concurrency and update rules.
