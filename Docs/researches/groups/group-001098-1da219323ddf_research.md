## `sources/bpf-next/drivers/clk/clk-si5341.c`
- Purpose: I2C/common-clock-framework driver for Silicon Labs Si5340/41/42/44/45 jitter attenuators/clock generators, modeling one PLL/VCO, multiple synthesizers, and per-output dividers/muxes.
- Important symbols/config:
  - `struct clk_si5341` is the device root; `clk_si5341_synth` and `clk_si5341_output` wrap CCF clocks.
  - Register topology is encoded by `si5341_reg_output_offset[]` / `si5341_reg_rdiv_offset[]`, switched by detected chip ID in `si5341_probe_chip_id()`.
  - `si5341_reg_defaults[]`, `si5341_send_preamble()`, and `si5341_finalize_defaults()` implement the vendor programming sequence when re-initialization is required.
  - DT properties drive runtime behavior: `silabs,reprogram`, `silabs,xaxb-ext-clk`, `silabs,iovdd-33`, `silabs,pll-m-num`, `silabs,pll-m-den`, per-output `silabs,format`, `silabs,common-mode`, `silabs,amplitude`, `silabs,synth-master`, `always-on`.
- Dependencies: `i2c`, `regmap` with paged register windows, Linux clk provider APIs, optional per-output regulators (`vddoN`), OF clock provider, sysfs attributes for lock/input status.
- Integration role:
  - Exposes a 3-level clock tree: PLL root, synths, outputs; OF lookup uses `(group, index)` where group `0=output`, `1=synth`, `2=PLL`.
  - Handles parent selection between up to 3 input pins plus XTAL/extclk, then programs synth fractional dividers and output `R` dividers.
  - Publishes status via sysfs: `input_present`, `pll_locked`, sticky variants, and `clear_sticky`.
- Risks:
  - `si5341_synth_program()` overwrites the result from `si5341_encode_44_32()` before checking it, so a bulk-write failure can be silently lost.
  - Several regmap writes in probe/output setup ignore return values, especially output format/common-mode/VDD mux programming.
  - `freq_vco` is cached in `si5341_clk_recalc_rate()` and then reused by synth logic; correctness depends on that root rate path being evaluated first or refreshed after reconfiguration.
- Study notes: this file is a good example of a Linux clk driver that combines vendor “magic” init scripts, paged regmap access, OF-described clock topology, and dynamic clock tree registration.

## `sources/bpf-next/drivers/clk/clk-si5351.c`
- Purpose: CCF/regmap driver for Si5351A/B/C programmable clock generators with XTAL/CLKIN/VXCO inputs, two PLLs, eight multisynth dividers, and up to eight outputs.
- Important symbols/config:
  - `struct si5351_driver_data` owns input clocks, PLL hw objects, multisynths, and clkouts.
  - `struct si5351_parameters` stores decoded P1/P2/P3 register triplets; `si5351_read_parameters()` / `si5351_write_parameters()` implement the AN619 register format.
  - Distinct clock ops exist for xtal/clkin gates, PLLs, multisynths, and clkouts.
  - DT parser fills `struct si5351_platform_data` from `silabs,pll-source`, `silabs,pll-reset-mode`, and per-output properties like `silabs,multisynth-source`, `silabs,clock-source`, `silabs,drive-strength`, `silabs,disable-state`, `clock-frequency`, `silabs,pll-master`, `silabs,pll-reset`.
- Dependencies: `i2c`, `regmap`, OF, Linux clk framework, `linux/rational.h` for fractional approximation, and `platform_data/si5351.h`.
- Integration role:
  - Maps the chip as a layered clock tree: inputs -> PLLA/PLLB or VXCO -> multisynths -> output dividers.
  - Registers an OF clock provider returning clkouts by single-cell index.
  - Applies policy from DT/platform data before clock registration, including parent muxing and output electrical behavior.
- Risks:
  - Variant B VXCO support is effectively stubbed: prepare warns “unsupported”, recalc returns `0`, and set_rate is a no-op.
  - Many low-level `si5351_set_bits()` / write calls ignore return values, so probe/setup can partially fail without surfacing the error.
  - Fractional approximation uses a fixed `1,000,000` denominator before `rational_best_approximation()`, which is practical but not maximal precision.
- Study notes: the file is structurally clean for comparing Linux CCF abstractions across layers; PLL and multisynth equations are documented inline and mirror the datasheet closely.

## `sources/bpf-next/drivers/clk/clk-si5351.h`
- Purpose: shared register map, limits, bitfields, and variant enum for the Si5351 driver.
- Important symbols/config:
  - Frequency and divider constraints: `SI5351_PLL_VCO_MIN/MAX`, multisynth/output min/max rates, integer/fractional divider bounds.
  - Register offsets and bit definitions for PLL input selection, output control, disable-state fields, parameter blocks, PLL reset, crystal load, and fanout enable.
  - `enum si5351_variant` distinguishes A, A3 (3-output MSOP), B, and C feature sets.
- Dependencies: included only by `clk-si5351.c`; no code or runtime state.
- Integration role: centralizes hardware ABI constants so the `.c` file can decode and program register layouts without duplicating magic numbers.
- Risks: the header hard-codes silicon limits and register encodings; if reused for a close-but-different derivative, misuse would be silent because there is no validation layer here.
- Study notes: useful reference when tracing P1/P2/P3 packing, output mux bit meanings, or which clocks exist on which variant.

## `sources/bpf-next/drivers/clk/clk-si544.c`
- Purpose: driver for Si544 programmable oscillators, exposing a single adjustable output clock with coarse divider programming plus fine ppm adjustment.
- Important symbols/config:
  - `struct clk_si544_muldiv` represents feedback divider, HS/LS dividers, and `delta_m` fine trim.
  - `si544_calc_muldiv()` computes a full retune; `si544_set_delta_m()` handles small changes via ADPLL trim.
  - Device speed grade is passed from match data into `max_freq`; constants define `FXO`, `FVCO_MIN`, divider limits, and fine-adjust range.
- Dependencies: `i2c`, `regmap`, Linux clk provider APIs, 64-bit math helpers.
- Integration role:
  - Registers a single OF clock provider (`of_clk_hw_simple_get`).
  - `set_rate()` chooses between a cheap trim-only update for <=950 ppm changes and a full disable/reprogram/calibrate cycle otherwise.
- Risks:
  - Full retune uses fixed sleeps (`10-12 ms`) after calibration rather than polling hardware status.
  - On reprogramming failure after output disable, comments note the state may be undefined and the output is left disabled.
  - No parent clock modeling exists; the internal XO assumptions are baked into formulas.
- Study notes: this is a compact example of a clock driver with two control planes: exact synthesizer programming and fine frequency steering.

## `sources/bpf-next/drivers/clk/clk-si570.c`
- Purpose: driver for Si570/Si571/Si598/Si599 programmable XO/VCXO parts, exposing one adjustable clock with “small change” and “large change” update paths.
- Important symbols/config:
  - `struct clk_si570` caches factory crystal frequency (`fxtal`), current dividers (`n1`, `hs_div`, `rfreq`), current output frequency, and optional divider register offset for 7 ppm parts.
  - `si570_get_defaults()` reads factory configuration from the chip, optionally skipping NVM recall via `silabs,skip-recall`.
  - DT properties used in probe: `temperature-stability`, `factory-fout`, optional `clock-frequency`.
- Dependencies: `i2c`, `regmap`, OF, Linux clk provider APIs, 64-bit arithmetic helpers.
- Integration role:
  - Registers a single clock provider.
  - Uses `si570_set_frequency_small()` for <3500 ppm moves by freezing M and only updating `RFREQ`; larger changes recompute `HS_DIV`/`N1`/`RFREQ` and use DCO freeze/newfreq sequencing.
- Risks:
  - Several `regmap_write()` calls in the update sequences ignore return values, so mid-sequence I/O errors can be missed.
  - Device initialization depends on DT-supplied `factory-fout`; a wrong value corrupts all later frequency calculations because `fxtal` is derived from it.
  - `determine_rate()` validates and computes feasibility but mostly leaves `req->rate` unchanged unless it fails, so rounding behavior is implicit rather than explicit.
- Study notes: the code clearly separates factory-calibration recovery from runtime tuning and is a good reference for Si570-specific freeze/newfreq sequences.

## `sources/bpf-next/drivers/clk/clk-sp7021.c`
- Purpose: platform clock controller driver for Sunplus SP7021, covering several PLL types plus a large table of gate clocks.
- Important symbols/config:
  - `struct sp_pll` abstracts PLL registers, bypass/power bits, divider field geometry, and special parameter storage for PLLTV/PLLA.
  - `DIV_TV` and `DIV_A` switch the rate logic into two special PLL implementations: `plltv_*` and `plla_*`.
  - `sp_clk_gates[]` encodes gate register/bit positions and whether a gate uses the external clock or system PLL as parent.
- Dependencies: MMIO (`readl`/`writel`), CCF, OF platform driver, `dt-bindings/clock/sunplus,sp7021-clkc.h`, `linux/hw_bitfield.h`.
- Integration role:
  - Maps three MMIO resources (clock, PLL, system).
  - Registers base PLLs (`plla`, `plle`, `pllf`, `plltv`, `pllsys`) plus derived fixed-rate outputs and then all gate clocks via a onecell provider.
- Risks:
  - `plla` is table-driven and only supports three hard-coded output rates from vendor data.
  - `plltv_fractional_div()` is search-based and optimized for closeness, not exact proof of optimality.
  - Global gate indexing depends entirely on external `CLK_*` numbering matching the registration order; the file itself provides little local guardrail.
- Study notes: this driver is useful for seeing three styles in one file: generic integer PLLs, a vendor-specific fractional PLL search, and mass gate registration.

## `sources/bpf-next/drivers/clk/clk-sparx5.c`
- Purpose: platform clock driver for Microchip Sparx5 DPLLs, each represented as a programmable divider with optional fractional “rotation” correction.
- Important symbols/config:
  - `struct s5_pll_conf` holds `div`, `pre_div`, `rot_sel`, `rot_dir`, `rot_ena`, and computed `freq`.
  - `s5_calc_freq()` implements the hardware rate equation; `s5_search_fractional()` brute-forces fractional settings around a chosen divider.
  - `clk_names[]` names nine exported clocks (`core`, `ddr`, `cpu2`, etc.).
- Dependencies: MMIO, CCF, OF platform driver, `dt-bindings/clock/microchip,sparx5.h`.
- Integration role:
  - Registers one clock per 32-bit register in the mapped DPLL block.
  - OF provider uses a single integer index to select one of the named DPLLs.
- Risks:
  - In `s5_calc_params()`, the exact-divisible path sets `conf->div` but never sets `conf->freq`; that makes `determine_rate()` return `0` and `set_rate()` reject exact-divider requests with `-EOPNOTSUPP`.
  - `set_rate()` requires `eff_rate == rate`, so near matches from the fractional search are rejected instead of rounded.
  - No explicit validation prevents a divider value of zero from being programmed if upstream inputs are malformed.
- Study notes: the file is small and easy to reason about; the most important logic is in the fractional search and the exact-match bug around `conf->freq`.

## `sources/bpf-next/drivers/clk/clk-stm32f4.c`
- Purpose: early-init RCC clock tree driver for STM32F4/F7 families, covering system clocks, PLLs, bus dividers, peripheral gates, RTC/LSE/LSI handling, and many SoC-specific auxiliary muxes.
- Important symbols/config:
  - Large static tables (`stm32f429_gates`, `stm32f469_gates`, `stm32f746_gates`, `stm32f769_gates`) encode gate name/parent/register-bit topology per chip family.
  - `struct stm32f4_pll`, `stm32f4_pll_div`, and `stm32f4_pll_ssc` model PLL VCOs, post-dividers, and spread-spectrum configuration.
  - `stm32f4_rcc_init()` is the core constructor invoked by `CLK_OF_DECLARE_DRIVER`; it builds the entire tree from MMIO registers and DT parent names.
  - Optional SSCG DT properties: `st,ssc-modfreq-hz`, `st,ssc-moddepth-permyriad`, `st,ssc-modmethod`.
- Dependencies: early OF clock init, MMIO, regmap/syscon for backup-domain write protection, CCF gate/mux/divider/composite helpers, STM32 dt-bindings.
- Integration role:
  - Provides indexed clock lookup that translates DT primary/secondary IDs into entries in a global `clks[]` array via gate maps.
  - Models both primary system sources (`hsi`, `hse`, PLLs, APB/AHB trees) and many secondary/audio/display/UART/I2C domain clocks.
- Risks:
  - Uses global static state (`base`, `clks`, `pdrm`, gate maps), so the code is architected as a singleton early-init driver.
  - Error handling after partial registration is coarse; failures often just free the top-level array and unmap registers without unregistering already-created clocks.
  - Backup-domain modification helpers are embedded in clock ops, so RTC/LSE-related clock changes have side effects beyond plain mux/gate control.
- Study notes: this is a large reference implementation for SoC-wide RCC modeling; the most useful reading path is `stm32f4_rcc_init()`, then PLL registration, then aux clock tables.

## `sources/bpf-next/drivers/clk/clk-stm32h7.c`
- Purpose: early-init RCC clock tree driver for STM32H7, modeling oscillators, system muxes, bus clocks, three PLL VCOs with output dividers, kernel clocks, RTC, and MCO outputs.
- Important symbols/config:
  - `struct composite_clk_cfg` plus `get_cfg_composite_div()` drive table-based creation of composite mux/div/gate clocks.
  - `struct stm32_pll_obj` combines a ready-gated PLL enable with an internal fractional-divider rate calculator.
  - Key static tables: `stm32_mclk`, `stm32_oclk`, `stm32_pll`, `stm32_odf`, `pclk`, and `kclk`.
- Dependencies: early OF init, MMIO, syscon/regmap for backup-domain write access, CCF composite helpers, STM32H7 dt-bindings.
- Integration role:
  - `stm32h7_rcc_init()` maps RCC, wires external DT parent names (`hse`, `lse`, `i2s`), registers fixed internal oscillators, then constructs the clock hierarchy into a `clk_hw_onecell_data`.
  - Exposes both high-level system clocks and a large set of peripheral/kernel clocks with dedicated muxes.
- Risks:
  - The expression `hws[CSI_KER_DIV122 + n] = ...` uses loop variable `n` after the oscillator-registration loop, which makes the index depend on the previous loop length and looks fragile/possibly wrong.
  - The VCO clocks returned by `clk_register_stm32_pll()` are registered but not stored in `hws[]`; only the named ODF outputs are indexed for later lookup.
  - Like the STM32F4 driver, this is global singleton-style code with little teardown logic.
- Study notes: read this as a table-driven composite-clock generator. The most important control flow is `stm32h7_rcc_init()` plus the PLL/OFD special ops that temporarily disable PLLs before divider updates.

## `sources/bpf-next/drivers/clk/clk-tps68470.c`
- Purpose: clock provider for the TPS68470 PMIC PLL outputs, exposing one programmable PMIC clock to camera/consumer drivers.
- Important symbols/config:
  - `clk_freqs[]` is a fixed table of supported rates (`19.2`, `20`, `24 MHz`) and the exact divider settings needed for PLL, buck, and boost domains.
  - `struct tps68470_clkdata` stores only `regmap`, cached `rate`, and one `clk_hw`.
  - `tps68470_clk_prepare()` enables PLL output A/B and then sets `PLL_EN`; `set_rate()` writes the full divider set and drive strength.
- Dependencies: parent MFD/regmap from `tps68470`, platform data for consumer aliases, CCF, clkdev registration.
- Integration role:
  - Registers a named clock (`tps68470-clk`) plus optional clkdev aliases for board-specific consumers.
  - Operates as a fixed-choice synthesizer rather than an arbitrary-rate generator.
- Risks:
  - Only three exact output rates are supported; `determine_rate()` rounds to the nearest table entry but `set_rate()` rejects anything not exact.
  - The consumer-registration loop ignores per-consumer failures until the end; an early error can be overwritten by later success.
  - Parent rate is unused throughout; this assumes the PMIC crystal source is fixed and correctly configured.
- Study notes: compact example of a PMIC clock driver where “rate programming” is really selecting among validated vendor presets.

## `sources/bpf-next/drivers/clk/clk-twl.c`
- Purpose: simple 32 kHz clock driver for TWL6030/TWL6032 PMIC blocks, exposing `clk32kg` and `clk32kaudio`.
- Important symbols/config:
  - `struct twl_clock_info` carries device type, register base, and one `clk_hw`.
  - `twl6032_clks[]` is a static two-entry description table with register bases `0x8C` and `0x8F`.
  - Enable/disable is done by writing `VREG_STATE`; TWL6030 additionally preserves/uses the power-group bits.
- Dependencies: TWL MFD I2C accessors (`twl_i2c_read_u8`/`write_u8`), platform driver, CCF onecell provider.
- Integration role:
  - Registers both 32 kHz outputs as always-available leaf clocks for DT consumers.
  - Returns a hard-coded `32768` Hz in `twl_clks_recalc_rate()`.
- Risks:
  - No hardware readback is used for `is_prepared`; the ops only implement prepare/unprepare/recalc.
  - The rate is fixed in software even if the underlying PMIC block is absent or misconfigured.
  - Error reporting during unprepare is minimal and only logs a generic message.
- Study notes: this is one of the simplest clk providers in the set; the main thing to understand is the PMIC state-register protocol rather than any clock math.

## `sources/bpf-next/drivers/clk/clk-twl6040.c`
- Purpose: clock driver for the TWL6040 audio codec McPDM functional clock (`pdmclk`), coupled to codec power sequencing and PLL reset quirks.
- Important symbols/config:
  - `struct twl6040_pdmclk` stores the parent `twl6040` device pointer, `clk_hw`, and a software `enabled` flag.
  - `twl6040_pdmclk_quirk_reset_clocks()` implements the documented Phoenix Audio IC erratum workaround by resetting HPPLL and LPPLL on prepare.
  - `recalc_rate()` delegates to `twl6040_get_sysclk()`.
- Dependencies: TWL6040 MFD API (`twl6040_power`, `twl6040_set_bits`, `twl6040_clear_bits`, `twl6040_get_sysclk`), platform driver, CCF.
- Integration role:
  - Registers a single OF clock provider returning `pdmclk`.
  - Acts as a power-managed functional clock, not just a pure register gate: prepare powers the codec on, applies resets, then marks the clock enabled.
- Risks:
  - `is_prepared()` reflects only the software `enabled` flag, not hardware state.
  - `unprepare()` suppresses errors except for leaving `enabled` unchanged when power-off fails.
  - Reset sequencing is unconditional during prepare; any future silicon revision differences would need new gating logic.
- Study notes: this file shows a clk provider used as a thin power/PLL orchestration shim around an audio PMIC rather than a general-purpose clock tree node.
