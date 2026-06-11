## `sources/bpf-next/drivers/clk/pxa/clk-pxa3xx.c`
Purpose: legacy non-DT/non-fully-converted PXA3xx clock init and rate logic. It models PLL/core/bus clocks, CKEN-gated peripheral clocks, and the DT fallback hook for `"marvell,pxa300-clocks"`.

Important symbols/configuration:
- Register layout and bitfields: `ACCR`, `ACSR`, `CKENA/B/C`, `AC97_DIV`, plus `ACCR_*` masks/selectors.
- Runtime helpers: `pxa3xx_get_clk_frequency_khz()`, `pxa3xx_clk_update_accr()`, `pxa3xx_is_ring_osc_forced()`.
- Read-only clock implementations:
  - `clk_pxa3xx_ac97_get_rate()`
  - `clk_pxa3xx_smemc_get_rate()`
  - `clk_pxa3xx_system_bus_get_rate()/get_parent()`
  - `clk_pxa3xx_core_get_parent()`
  - `clk_pxa3xx_run_get_rate()`
  - `clk_pxa3xx_cpll_get_rate()`
- Clock description tables: `pxa3xx_clocks`, per-SoC variants `pxa300_310_clocks`, `pxa320_clocks`, `pxa93x_clocks`.
- Base registration: fixed oscillators, fixed factors (`spll_624mhz`, `ring_osc_60mhz`), dummy aliases, and CKEN registration via `clk_pxa_cken_init()`.

Dependencies/integration:
- Uses Linux common clock framework, PXA-specific helpers from `"clk-pxa.h"` / `<linux/clk/pxa.h>`, CPU ID helpers (`cpu_is_pxa*()`), and `pxa3xx_smemc_get_memclkdiv()`.
- Uses ARM coprocessor instructions (`mrc`/`mcr` on `p14`) to read/write `XCLKCFG`, so this is tightly tied to PXA3xx CPU hardware behavior.
- `CLK_OF_DECLARE()` enables very early DT-based registration.

Risks:
- `pxa3xx_get_clk_frequency_khz()` prints fractional MHz using the wrong array entries (`clks[0]` with RO print, `clks[1]` with run print, etc.); diagnostics may be misleading.
- `pxa3xx_clk_update_accr()` busy-waits on `ACSR` convergence with no timeout.
- `clk_pxa3xx_cpll_get_rate()` still contains `pr_info("RJK: ...")`, which looks like leftover debug logging in a hot path.
- Several tables encode hardware assumptions directly (`hss_mult`, `smcfs_mult`, CKEN bit split across `CKENA/B`); wrong silicon match would misclock peripherals.

Study notes:
- The core model is: fixed oscillators -> PLL-derived clocks -> muxed `core`/`system_bus` -> CKEN-gated consumer clocks.
- Ring oscillator fallback (`ACCR_D0CS`) is central: many parent selectors dynamically switch between safe 60 MHz and normal PLL paths.

## `sources/bpf-next/drivers/clk/qcom/Kconfig`
Purpose: Kconfig surface for Qualcomm clock support, defining the umbrella `COMMON_CLK_QCOM` option plus a very large set of SoC/subsystem-specific clock controller drivers.

Important symbols/configuration:
- Base booleans:
  - `KRAIT_CLOCKS` selects `KRAIT_L2_ACCESSORS`
  - `QCOM_GDSC` selects `PM_GENERIC_DOMAINS if PM`
- Top-level menu:
  - `COMMON_CLK_QCOM` depends on `OF` and `ARCH_QCOM || COMPILE_TEST`
  - Selects shared infrastructure: `RATIONAL`, `REGMAP_MMIO`, `RESET_CONTROLLER`, `INTERCONNECT`, `INTERCONNECT_CLK`
- Per-driver configs follow common patterns:
  - Global clock controllers (`*_GCC`)
  - Display/camera/video/GPU/TCSR/LPASS/APCS/APSS/IPQ/NSSCC families
  - PLL-only blocks (`QCOM_A53PLL`, `QCOM_A7PLL`, `IPQ_APSS_PLL`, `QCOM_HFPLL`)

Dependencies/integration:
- This file is the build-time entry point feeding the companion `drivers/clk/qcom/Makefile`.
- Many subsystem drivers depend on their matching GCC symbol (`select CLK_*_GCC` or `depends on *_GCC`), enforcing registration order at config time.
- `QCOM_GDSC` is repeatedly selected where power domains are exposed alongside clocks.

Risks:
- This file mixes `select` and `depends on` heavily; changes must preserve bootstrapping relationships or drivers may compile without required root clocks.
- There are formatting inconsistencies (for example `IPQ_NSSCC_9574` indentation, some help text alignment) that make maintenance noisier.
- There is an apparent duplicate symbol definition for `SM_VIDEOCC_8450` near the end of the file; duplicate config blocks are easy to desynchronize.

Study notes:
- The organization is SoC-family driven, not subsystem-library driven.
- New clock drivers typically need both a `config` here and a matching `obj-$(CONFIG_...)` entry in the Makefile.

## `sources/bpf-next/drivers/clk/qcom/Makefile`
Purpose: maps Qualcomm clock Kconfig symbols to object files and assembles the shared `clk-qcom.o` support library.

Important symbols/configuration:
- Core library:
  - `obj-$(CONFIG_COMMON_CLK_QCOM) += clk-qcom.o`
  - `clk-qcom-y` aggregates shared primitives: `common.o`, `clk-regmap.o`, PLL/RCG/branch helpers, reset and optional `gdsc.o`.
- Feature-gated shared pieces:
  - `clk-qcom-$(CONFIG_KRAIT_CLOCKS) += clk-krait.o`
  - `clk-qcom-$(CONFIG_QCOM_GDSC) += gdsc.o`
- Per-driver build rules are keyed directly from the Kconfig symbols.

Dependencies/integration:
- This file is the concrete build realization of `Kconfig`.
- SoC drivers rely on the shared `clk-qcom.o` helper library compiled when `COMMON_CLK_QCOM` is enabled.
- Several configs build multiple translation units together (for example APCS MSM8996, Kaanapali CAM BIST, SA8775P dual DISPCC).

Risks:
- The comment says “Keep alphabetically sorted by config”, but additions need careful review because multi-object lines make ordering drift easy.
- There are suspicious object list entries:
  - `obj-$(CONFIG_CLK_GLYMUR_GPUCC) += gpucc-glymur.o gxclkctl-kaanapali.o`
  - `obj-$(CONFIG_CLK_KAANAPALI_GPUCC) += gpucc-kaanapali.o gxclkctl-kaanapali.o`
  - `obj-$(CONFIG_SM_GPUCC_8750) += gpucc-sm8750.o gxclkctl-kaanapali.o`
  These reuse `gxclkctl-kaanapali.o` across unrelated configs and may be intentional shared code, but it is a build-coupling hotspot.
- The Makefile must stay synchronized with `Kconfig`; missing or extra object mappings silently break coverage.

Study notes:
- Read this alongside `Kconfig` to understand which C files are root providers versus shared helpers.
- Multi-object entries often indicate split controllers or shared sub-block implementations.

## `sources/bpf-next/drivers/clk/qcom/a53-pll.c`
Purpose: platform driver for Qualcomm A53 PLL blocks used on MSM8916-era systems, exposing the PLL as a clock provider and optionally deriving supported rates from OPP data.

Important symbols/configuration:
- Fallback table `a53pll_freq[]` contains hardcoded integer-multiplier frequencies from 998.4 MHz to 1.4016 GHz.
- `qcom_a53pll_get_freq_tbl()`:
  - fetches `"xo"` parent clock
  - loads OPP table via `devm_pm_opp_of_add_table()`
  - builds a dynamic `pll_freq_tbl` from OPP frequencies divisible by `xo_freq`
- Probe sets register offsets for classic PLL registers (`l_reg`, `m_reg`, `n_reg`, `config_reg`, `mode_reg`, `status_reg`), uses `clk_pll_sr2_ops`, and registers a provider named `a53pll@...`.

Dependencies/integration:
- Depends on DT-compatible nodes:
  - `"qcom,msm8226-a7pll"`
  - `"qcom,msm8916-a53pll"`
  - `"qcom,msm8939-a53pll"`
- Integrates with OPP if present; otherwise falls back to hardcoded table.
- Uses regmap-MMIO and the `clk_pll`/`clk_regmap` framework helpers.

Risks:
- `qcom_a53pll_get_freq_tbl()` increments `i` on every OPP iteration even when a non-divisible frequency is skipped, so the generated table may contain zeroed holes before the sentinel.
- `dev_pm_opp_put(opp)` is skipped on the `continue` path for non-divisible frequencies, which is a visible reference-leak risk.
- Only integer `l` and `n = 1` entries are generated dynamically; non-integer PLL rates are intentionally excluded.

Study notes:
- This driver is more policy-aware than most PLL drivers because it treats OPP as the source of valid performance points.
- The unique clock name suffixing with `@unit-address` avoids collisions when multiple PLL nodes exist.

## `sources/bpf-next/drivers/clk/qcom/a7-pll.c`
Purpose: minimal Qualcomm A7 PLL driver for SDX55-class hardware using the Lucid alpha PLL implementation.

Important symbols/configuration:
- Single static PLL instance `a7pll`:
  - offset `0x100`
  - parent `"bi_tcxo"`
  - ops `clk_alpha_pll_lucid_ops`
- Static config `a7pll_config` programs Lucid PLL control registers.
- Probe reads `LUCID_PLL_OFF_L_VAL`; only calls `clk_lucid_pll_configure()` when `l_val == 0`.

Dependencies/integration:
- Uses `clk-alpha-pll.h` helpers and regmap-MMIO.
- Exposed via DT compatible `"qcom,sdx55-a7pll"`.
- Registered as an OF clock provider through `devm_of_clk_add_hw_provider()`.

Risks:
- `a7pll` is a global mutable object; probe-time configuration assumes one compatible instance per system.
- The “configure only if `l_val` is zero” rule assumes boot firmware already programmed valid settings otherwise; bad firmware state will be preserved rather than corrected.

Study notes:
- Compared with `a53-pll.c`, this file is intentionally simple: fixed PLL topology, one compatible, no OPP-derived rate table.
- The existing-register check is the main guard against clobbering firmware-initialized clocks.

## `sources/bpf-next/drivers/clk/qcom/apcs-msm8916.c`
Purpose: APCS CPU clock mux/divider driver for MSM8916-family systems, sitting on top of a parent regmap and exposing an `a53mux@...` clock.

Important symbols/configuration:
- Parent map `gpll0_a53cc_map[] = { 4, 5 }` and `pdata[]` define `aux` (`gpll0_vote`) and `pll` (`a53pll`) parents.
- `a53cc_notifier_cb()` handles `PRE_RATE_CHANGE` by switching to a safe mux/divider via `mux_div_set_src_div(md, 4, 3)` (comment says 400 MHz safe frequency).
- Probe configures a `clk_regmap_mux_div` at register offset `0x50`, sets `CLK_IS_CRITICAL | CLK_SET_RATE_PARENT`, registers a notifier on the parent PLL clock, then exposes the mux clock via OF.

Dependencies/integration:
- Relies on the parent device exporting a regmap.
- Requires access to the parent clock (`devm_clk_get(parent, NULL)`) so it can register the notifier.
- Uses the shared `clk-regmap-mux-div` implementation.

Risks:
- Safe-rate switching only occurs on `PRE_RATE_CHANGE`; there is no matching explicit restore logic in the notifier, so the normal framework path must complete the retargeting correctly.
- Cleanup depends on `.remove` calling `clk_notifier_unregister()`; failed probe paths are handled, but notifier lifetime is a key correctness point.

Study notes:
- This driver is not the PLL itself; it is the CPU clock selector that protects the CPU while the PLL changes underneath.
- The unique name derived from the parent node avoids collisions across multiple APCS instances.

## `sources/bpf-next/drivers/clk/qcom/apcs-msm8996.c`
Purpose: early APCS auxiliary clock setup for MSM8996, forcing a stable fixed-rate `sys_apcs_aux` clock used during CPU cluster PLL bring-up.

Important symbols/configuration:
- Register constants:
  - `APCS_AUX_OFFSET = 0x50`
  - `APCS_AUX_DIV_MASK = GENMASK(17, 16)`
  - divisor programmed to `APCS_AUX_DIV_2`
- Probe:
  - obtains parent regmap
  - programs the divider bits
  - waits `udelay(5)` for hardware-mandated stabilization
  - registers a fixed-rate clock `"sys_apcs_aux"` at 300 MHz
- Uses `postcore_initcall()` instead of standard module macro registration.

Dependencies/integration:
- Depends on parent-provided regmap.
- Exposes the auxiliary CPU-parent clock early enough for other CPU clock setup code to consume it.
- Intentionally avoids a more accurate parent/divider representation and instead publishes a fixed-rate clock for bootstrap simplicity.

Risks:
- Return value of `regmap_read()` is ignored; the code proceeds to `regmap_update_bits()` regardless.
- The fixed 300 MHz rate is an explicit modeling shortcut; if the underlying source changes in future silicon, consumers would still see 300 MHz.
- Early init ordering is deliberate; moving this driver later would risk CPU bootstrap regressions.

Study notes:
- This file is mainly about boot ordering and safe CPU bring-up, not general dynamic clock management.
- The comments explain the design tradeoff unusually clearly: correctness of early registration beats perfect parent modeling.

## `sources/bpf-next/drivers/clk/qcom/apcs-sdx55.c`
Purpose: SDX55/SDX65 APCS CPU mux/divider driver with PLL rate-change protection and an added power-domain attachment workaround for CPU0.

Important symbols/configuration:
- Parent map `apcs_mux_clk_parent_map[] = { 0, 1, 5 }` with parents `"ref"`, `"aux"`, `"pll"`.
- `a7cc_notifier_cb()` switches to a safe setting on `PRE_RATE_CHANGE` via `mux_div_set_src_div(md, 1, 2)`.
- Probe sets up `clk_regmap_mux_div` at offset `0x8`, registers a notifier on the `"pll"` parent, exposes the OF clock provider, then attaches CPU0 to its PM domain with `PD_FLAG_ATTACH_POWER_ON`.

Dependencies/integration:
- Requires parent regmap and a `"pll"` clock from the parent device.
- Uses `get_cpu_device(0)` and generic PM domain APIs in addition to clock APIs.
- Designed for platforms lacking a dedicated CPU driver / hardware-specific cpufreq driver, per the in-file comment.

Risks:
- PM-domain attach is bolted into a clock driver because no better owner exists; this is practical but cross-subsystem coupling.
- The driver name string is `"qcom-sdx55-acps-clk"` while the file and description say APCS; the visible typo can complicate matching/log search.
- Remove path detaches the CPU PM domain unconditionally; probe failure paths before attach are handled, but attach ownership is still non-obvious.

Study notes:
- This driver combines clock-safety logic and a platform workaround.
- The comment around PM-domain attach is important context: this file owns more than just clock registration because of a platform integration gap.

## `sources/bpf-next/drivers/clk/qcom/apss-ipq-pll.c`
Purpose: shared APSS alpha-PLL driver for multiple IPQ SoCs, selecting one of several PLL implementations/configs from DT match data.

Important symbols/configuration:
- Three reusable PLL templates:
  - `ipq_pll_huayra`
  - `ipq_pll_stromer`
  - `ipq_pll_stromer_plus`
- Per-SoC `alpha_pll_config` blocks:
  - `ipq5018_pll_config`
  - `ipq5332_pll_config`
  - `ipq6018_pll_config`
  - `ipq8074_pll_config`
  - `ipq9574_pll_config`
- `struct apss_pll_data` couples `pll_type`, PLL object, and config.
- Probe:
  - creates regmap
  - pulls match data
  - calls either `clk_alpha_pll_configure()` or `clk_stromer_pll_configure()`
  - registers provider

Dependencies/integration:
- DT-compatible driven:
  - `"qcom,ipq5018-a53pll"`
  - `"qcom,ipq5332-a53pll"`
  - `"qcom,ipq6018-a53pll"`
  - `"qcom,ipq8074-a53pll"`
  - `"qcom,ipq9574-a73pll"`
- Uses `clk-alpha-pll` shared tables/ops for several hardware PLL flavors.

Risks:
- The same static PLL objects are reused across SoC match cases; this assumes only one relevant instance per boot.
- Probe always configures the PLL, unlike `a7-pll.c`; if firmware had already set a required special state, it is overwritten.
- The match table mixes `a53pll` and `a73pll` compatible naming across families, so consumers must rely on DT compatibility rather than clock name semantics.

Study notes:
- This file is a good example of match-data-driven driver reuse: logic stays constant while PLL ops/configs vary by SoC.
- The actual exposed clock name is uniformly `"a53pll"` in the static templates, independent of the compatible string.

## `sources/bpf-next/drivers/clk/qcom/apss-ipq5424.c`
Purpose: APSS/L3 clock controller for IPQ5424, modeling CPU and L3 PLLs, their RCG sources, branch clocks, and an interconnect clock link.

Important symbols/configuration:
- Two alpha PLLs:
  - `ipq5424_apss_pll` at `0x0`
  - `ipq5424_l3_pll` at `0x10000`
- Two RCGs with frequency tables:
  - `apss_silver_clk_src`: 816 MHz, 1.416 GHz, 1.8 GHz
  - `l3_clk_src`: 816 MHz, 984 MHz, 1.272 GHz
- Critical branches:
  - `apss_silver_core_clk`
  - `l3_core_clk`
  Both are `CLK_IS_CRITICAL | CLK_SET_RATE_PARENT`.
- `qcom_cc_desc` also carries interconnect metadata:
  - `icc_hws` mapping `{ MASTER_CPU, SLAVE_L3, L3_CORE_CLK }`
  - `sync_state = icc_sync_state`

Dependencies/integration:
- Uses the common Qualcomm clock-controller framework (`qcom_cc_probe()`), alpha PLL support, RCG/branch helpers, and interconnect bindings.
- Exposes named clock IDs from `dt-bindings/clock/qcom,apss-ipq.h`.
- `driver_data` enumerates alpha PLLs for common framework setup.

Risks:
- Arrays and identifiers use the typo `ipa5424_*` in several names (`ipa5424_apss_plls`, `ipa5424_apss_driver_data`); harmless if consistent, but error-prone.
- Frequency tables contain only PLL-parented entries; no explicit lower-speed safe entries are modeled in the table itself.
- Critical CPU/L3 clocks mean registration/order failures are high impact.

Study notes:
- This file is one of the few in the set that explicitly ties clock registration to interconnect topology.
- Parent indices use DT parent slots (`DT_XO`, `DT_CLK_REF`) instead of fixed `fw_name` strings, making the provider wiring more positional.

## `sources/bpf-next/drivers/clk/qcom/apss-ipq6018.c`
Purpose: APSS clock controller for IPQ6018-family hardware, registering an APCS alias clock source/core clock and, on some IPQ53xx variants, adding a notifier that switches parents around CPU rate changes.

Important symbols/configuration:
- Parent options: `xo`, `gpll0`, `pll`, mapped to selector values `0`, `4`, `5`.
- Registered clocks:
  - `apcs_alias0_clk_src` (`clk_rcg2_mux_closest_ops`, offset `0x50`)
  - `apcs_alias0_core_clk` branch at `0x58`, critical
- `cpu_clk_notifier_fn()`:
  - `PRE_RATE_CHANGE` -> switch source parent to `P_GPLL0`
  - `POST_RATE_CHANGE` / `ABORT_RATE_CHANGE` -> restore `P_APSS_PLL_EARLY`
- Probe gates notifier registration on `soc_id` being one of `QCOM_ID_IPQ5332`, `IPQ5322`, `IPQ5300`.

Dependencies/integration:
- Uses Qualcomm SMEM API to read SoC ID.
- Uses `qcom_cc_really_probe()` with parent regmap obtained from the parent device.
- Clock IDs come from `dt-bindings/clock/qcom,apss-ipq.h`.

Risks:
- The notifier is registered on `hw->clk` of the mux source itself, not directly on the PLL; that is intentional here but easy to misunderstand when modifying.
- Variant-specific scaling support is hardcoded by SoC ID; adding new scalable variants requires updating this switch.
- Driver name is `"qcom,apss-ipq6018-clk"` including a comma, which is unusual for a platform driver name and can make diagnostics look like a compatible string.

Study notes:
- This file is similar in intent to the MSM8916/SDX55 APCS drivers, but the safe-parent logic is implemented as a notifier on the exported clock itself.
- `clk_rcg2_mux_closest_ops` indicates parent changes are chosen with rate closeness logic rather than a fixed table-only path.

## `sources/bpf-next/drivers/clk/qcom/cambistmclkcc-kaanapali.c`
Purpose: camera BIST MCLK controller for Kaanapali, providing one PLL plus eight independently selectable MCLK outputs for camera test/bring-up use.

Important symbols/configuration:
- PLL:
  - `cam_bist_mclk_cc_pll0` (Rivian EKO T type) configured to 960 MHz
- Eight nearly identical shared RCGs:
  - `cam_bist_mclk_cc_mclk0_clk_src` through `...mclk7...`
  - parent choices: `bi_tcxo`, PLL even output, PLL main output
  - rate table: 19.2 MHz, 24 MHz, 68.571429 MHz
- Eight corresponding branch clocks `cam_bist_mclk_cc_mclk[0-7]_clk`.
- Descriptor marks a critical CBCR `0x40e0` as `CAM_BIST_MCLK_CC_SLEEP_CLK`.

Dependencies/integration:
- Uses Qualcomm common clock framework with `use_rpm = true`.
- Exposes clock IDs from `dt-bindings/clock/qcom,kaanapali-cambistmclkcc.h`.
- Driver data lists alpha PLLs and critical CBCRs for common setup.

Risks:
- The file includes several headers it does not visibly use (`clk-pll.h`, divider/mux headers, `gdsc.h`, `reset.h`), which suggests codegen/template residue and makes maintenance noisier.
- The “critical CBCR” is named as a sleep clock in the comment, but there is no explicit clock object for it in this file; the descriptor relies on raw register knowledge.
- Extensive repetition across eight MCLK channels means future edits can drift between channels.

Study notes:
- This is a compact subsystem controller: one PLL fan-outs into eight programmable test clocks.
- `hw_clk_ctrl = true` on the RCGs indicates hardware-controlled sharing behavior matters for these outputs.

## `sources/bpf-next/drivers/clk/qcom/cambistmclkcc-sm8750.c`
Purpose: SM8750 variant of the camera BIST MCLK controller, similar to Kaanapali but with a different PLL type/VCO table and an explicit sleep clock source RCG.

Important symbols/configuration:
- PLL:
  - `cam_bist_mclk_cc_pll0` uses Rivian ELU ops/VCOs
  - config still targets 960 MHz
- Eight MCLK source RCGs plus eight branch clocks, same general pattern as Kaanapali.
- Additional `cam_bist_mclk_cc_sleep_clk_src`:
  - parent `DT_SLEEP_CLK`
  - rate table fixed at 32 kHz
- Critical CBCR list uses `0x40f8` for `CAM_BIST_MCLK_CC_SLEEP_CLK`.

Dependencies/integration:
- Uses `qcom_cc_probe()` with `use_rpm = true`.
- Exposes DT clock IDs from `dt-bindings/clock/qcom,sm8750-cambistmclkcc.h`.
- Shared `clk-alpha-pll`, RCG, branch, regmap infrastructure.

Risks:
- Like the Kaanapali variant, the branch corresponding to the sleep clock is not explicitly modeled in the visible code; only the source and raw critical CBCR are present.
- Large amounts of repeated boilerplate across MCLK channels and across SoC variants increase the risk of subtle divergence.
- Parent enum includes `P_SLEEP_CLK`, but only the sleep source RCG uses it; this split modeling is easy to misread.

Study notes:
- Compare this file with the Kaanapali version to see Qualcomm’s common pattern: same clock topology, different PLL implementation and one extra low-speed source.
- The added 12 MHz option in the MCLK frequency table is a visible functional difference versus the Kaanapali variant.

## `sources/bpf-next/drivers/clk/qcom/camcc-kaanapali.c`
Purpose: full camera clock controller for Kaanapali, defining PLLs, postdivs, dozens of RCG/branch clocks, power domains (GDSCs), and reset lines for the camera subsystem.

Important symbols/configuration:
- PLL block:
  - Eight PLLs `cam_cc_pll0`..`cam_cc_pll7`
  - Several postdiv outputs (`*_out_even`, `*_out_odd`) feeding downstream clock trees
- Source clocks:
  - Many `clk_rcg2` instances for CAMNOC, CCI, CSI timers, CSID/CPHY, CRE, ICP, IFE Lite, IPE, JPEG, OFE, TFE, debug, AHB/XO
  - Frequency tables encode the supported operating points directly
- Branch clocks:
  - Large set of leaf/interface clocks, often with `CLK_SET_RATE_PARENT`
- Power/reset:
  - GDSCs: `cam_cc_titan_top_gdsc`, `cam_cc_ipe_0_gdsc`, `cam_cc_ofe_gdsc`, `cam_cc_tfe_[0-2]_gdsc`
  - reset map entries like `CAM_CC_DRV_BCR`, `CAM_CC_ICP_BCR`, `CAM_CC_TFE_*_BCR`
- Common-driver integration:
  - `cam_cc_kaanapali_desc` includes clocks, resets, GDSCs, `use_rpm = true`, alpha PLL metadata, and raw critical CBCRs

Dependencies/integration:
- Uses Qualcomm camera DT bindings `qcom,kaanapali-camcc.h`.
- Leans heavily on the common Qualcomm clock framework plus alpha PLL, branch, RCG, reset, and GDSC helpers.
- Parent references are a mix of DT parent indices and internal PLL/postdiv `clk_hw` pointers.

Risks:
- This file is heavily table-driven and very large; consistency between frequency tables, parent maps, branch names, reset IDs, and GDSC relationships is the main maintenance challenge.
- Frequency tables use fractional divisors such as `1.5`, `2.5`, `3.5`, `4.5`, `8.5`; correctness depends on the `F()` macro and RCG implementation supporting those encodings exactly.
- Several subsystem clocks share common sources; rate changes can have wide fan-out because almost every branch sets `CLK_SET_RATE_PARENT`.
- Raw critical CBCR register addresses are maintained separately from clock object definitions, so register drift is possible.

Study notes:
- The structure is: PLLs/postdivs -> RCG source clocks -> branch clocks -> optional GDSC/reset control around functional blocks.
- Groupings in the names reflect camera IP blocks directly: CAMNOC, CCI, CSID/CSIPHY, CRE, ICP, IFE Lite, IPE, OFE, TFE, QDSS.
