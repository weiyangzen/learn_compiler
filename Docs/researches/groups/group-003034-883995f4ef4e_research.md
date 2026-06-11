## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8450.c`
- Purpose: Qualcomm TLMM pinctrl description for `qcom,sm8450-tlmm`; this is mostly SoC data plumbing into the generic MSM pinctrl core via `msm_pinctrl_probe()`.
- Important symbols: `PINGROUP`, `SDC_QDSD_PINGROUP`, and `UFS_RESET` synthesize `struct msm_pingroup` entries; `sm8450_pins` defines 214 pins with GPIOs `0..209` plus `UFS_RESET` and SDC2 pins; `sm8450_groups` is the authoritative mux table.
- Configuration/data model: `REG_SIZE` is `0x1000`; normal GPIO groups use fixed bit positions for mux/pull/drive/OE/IRQ fields; `sm8450_tlmm` sets `.ngpios = 211`, `.egpio_func = 9`, and provides a PDC wake IRQ map through `sm8450_pdc_map`.
- Dependencies: relies on `pinctrl-msm.h` macros/types (`PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, `msm_pinctrl_probe`) plus standard platform/of/module glue.
- Integration role: binds through `sm8450_tlmm_of_match`, registers as an `arch_initcall`, and exposes all mux options to DT consumers; SDC/UFS pins are modeled as special non-GPIO groups with custom register layouts.
- Risks: this file is almost entirely hand-maintained tables, so correctness depends on enum/group ordering staying aligned; visible data hygiene issue: `prng_rosc_groups` repeats `"gpio81"`, which is harmless to compile but suspicious for review.
- Study notes: the key reading path is `enum sm8450_functions` -> `*_groups[]` arrays -> `sm8450_functions[]` -> indexed `sm8450_groups[]`; dummy/blank groups are intentionally preserved to keep pin index == group index.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8550-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for `qcom,sm8550-lpass-lpi-pinctrl`, describing a much smaller audio-focused GPIO block rather than the main TLMM.
- Important symbols: `enum lpass_lpi_functions`, `sm8550_lpi_pins` for GPIO `0..22`, `sm8550_groups` built with `LPI_PINGROUP`, and `sm8550_functions` built with `LPI_FUNCTION`.
- Configuration/data model: groups encode per-pin slew configuration in the second `LPI_PINGROUP` argument, with several pins using `LPI_NO_SLEW`; muxing centers on DMIC, I2S, Slimbus, SoundWire (`swr_*`, `wsa_*`) and external master clock options.
- Dependencies: depends on `pinctrl-lpass-lpi.h` for `struct lpi_pingroup`, `struct lpi_function`, probe/remove helpers, and LPI-specific macros; standard platform driver boilerplate only wraps the variant data.
- Integration role: `lpi_pinctrl_probe` consumes `sm8550_lpi_data` from the OF match table; the file contributes only static variant metadata, not custom runtime logic.
- Risks: heavy pin sharing means many functions compete for the same small pin set, so DT mistakes can silently create impossible mux combinations; no wakeirq or special GPIO interrupt mapping is described here because that is delegated to the common LPI layer.
- Study notes: compare this file with other `*-lpass-lpi.c` variants, not TLMM files; the main differences tend to be function inventory, pin-to-group membership, and optional per-variant flags.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8550.c`
- Purpose: main TLMM description for `qcom,sm8550-tlmm`; structurally similar to SM8450 but with a different mux inventory and slightly richer register description.
- Important symbols: `PINGROUP` adds `.i2c_pull_bit = 13`; `sm8550_pins` again models GPIO `0..209` plus UFS/SDC2; `enum sm8550_functions` is much larger, adding `i2chub0_*`, mirrored QUP lanes, GNSS-related signals, and separate `coex_uart*_rx/tx`.
- Configuration/data model: `sm8550_tlmm` sets `.ngpios = 211`, `.egpio_func = 9`, and attaches `sm8550_pdc_map`; special groups for `UFS_RESET` and `SDC2_*` use dedicated register layouts instead of normal GPIO control bits.
- Dependencies: same MSM pinctrl core dependency pattern as SM8450 through `pinctrl-msm.h`; probe path is a thin wrapper around `msm_pinctrl_probe`.
- Integration role: exports the complete DT-visible mux matrix for SM8550 TLMM, including wake-capable GPIO-to-PDC routing and dummy placeholders to preserve index synchronization with pin descriptors.
- Risks: table maintenance is the real failure mode here; function arrays, group arrays, enum order, and `PINGROUP(... f1..f9 ...)` slots must stay synchronized. The many alternate QUP lane aliases (`qup2_se0_l*_mir*`) are particularly easy to miswire in later edits.
- Study notes: this file marks a transition toward more complex per-pin policy than SM8450: dedicated I2C pull control, more mirrored serial-engine routing, and more dummy groups in the 138+ range where pins exist but have limited mux choices.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8650-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for `qcom,sm8650-lpass-lpi-pinctrl`, closely related to the SM8550 LPASS block but with extra QCA SoundWire options and a variant flag.
- Important symbols: same overall structure as the SM8550 LPI file, but `enum lpass_lpi_functions` adds `qca_swr_clk`/`qca_swr_data`; `sm8650_groups` places those alternates on pins 19 and 20.
- Configuration/data model: `sm8650_lpi_data` sets `.flags = LPI_FLAG_SLEW_RATE_SAME_REG`, which is the main visible ABI/configuration change from SM8550; many groups use literal slew value `11`, while DMIC-related pins still use `LPI_NO_SLEW`.
- Dependencies: relies on `pinctrl-lpass-lpi.h` for the variant abstraction, common probe/remove functions, and the meaning of `LPI_FLAG_SLEW_RATE_SAME_REG`.
- Integration role: purely declarative variant registration through the OF match table; no SoC-specific probe logic is present.
- Risks: because the variant differs only in data, subtle copy/paste errors are easy to miss; visible behavioral sensitivity is concentrated in the new flag and the added `qca_swr_*` alternatives sharing pins with `i2s4_*` and `slimbus_*`.
- Study notes: this is best read as a delta against SM8550 LPASS LPI: same pin count, nearly same mux matrix, one extra function pair, and one variant capability flag.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8650.c`
- Purpose: TLMM description for `qcom,sm8650-tlmm`; it extends the MSM pattern further with more mux slots, more explicit wakeup bits, and broader `egpio` usage.
- Important symbols: `PINGROUP` now accepts 10 alternate functions plus GPIO and sets `.nfuncs = 11`; it also adds `.intr_wakeup_present_bit = 6`, `.intr_wakeup_enable_bit = 7`, and moves `.intr_target_bit` to `8`; `UFS_RESET` now takes separate control and IO offsets.
- Configuration/data model: `sm8650_tlmm` exposes `.ngpios = 211`, `.egpio_func = 10`, and a large `sm8650_pdc_map`; `egpio_groups` includes both low pins `0..7` and high pins `165..209`, unlike earlier SoCs where egpio was mostly high GPIOs.
- Dependencies: same `pinctrl-msm.h` dependency chain, with all runtime behavior delegated to the generic MSM pinctrl driver.
- Integration role: defines the DT-facing mux ABI for SM8650, including new functions like `do_not`, `gnss_adc*`, split `qlink_big_*`/`qlink_little_*`, and adjusted interrupt register semantics.
- Risks: visible data oddities suggest review targets: `qup2_se5_groups` repeats `"gpio23"`, `nav_gpio0_groups` and `nav_gpio3_groups` both use `"gpio154"`, and the widened egpio exposure raises the cost of a wrong `egpio_func` index. These may be intentional, but they are worth cross-checking against hardware tables.
- Study notes: this file is a good reference for evolutionary changes in Qualcomm TLMM bindings: more mux fan-out per pin, wakeup-specific interrupt bits, and greater mixing of test/debug, serial-engine, and secondary GPIO modes.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8750.c`
- Purpose: newest TLMM variant here, for `qcom,sm8750-tlmm`; it further scales the data model to 216 GPIOs plus special pins and adds newer display/test/wireless mux options.
- Important symbols: `PINGROUP` now carries 11 alternates plus GPIO (`.nfuncs = 12`), with the last slot explicitly commented as egpio mode; `sm8750_pins` covers GPIO `0..214`, then `UFS_RESET` and SDC2 pins; `sm8750_tlmm` sets `.ngpios = 216` and `.egpio_func = 11`.
- Configuration/data model: same interrupt wake bits as SM8650; special register offsets move again (`UFS_RESET(0xe2004, 0xe3000)`, SDC2 base `0xdb000`); new mux inventory includes `mdp_esync*`, `mdp_vsync5_out`, `wcn_sw`, `wcn_sw_ctrl`, and `tsense_pwm4`.
- Dependencies: still a pure data client of `pinctrl-msm.h` and the MSM pinctrl core; probe/registration logic is unchanged apart from the compatible string.
- Integration role: this file is the authoritative pin/function/wakeirq map for SM8750 DTs and reflects the largest pin-space and egpio exposure of the set, including egpio on low, mid, and high GPIO ranges.
- Risks: as with all these drivers, correctness is table-driven. Visible review candidates include duplicated `"gpio41"` in `cmu_rng_groups`, mixed multi-location assignments for functions like `uim1_*`, and a very large `egpio_groups` surface that depends on `egpio_func` staying aligned with the final mux slot.
- Study notes: SM8750 is the clearest example of the pattern’s growth: more pins, more alternates per pin, more special-purpose display and wireless muxes, and denser reuse of the same pads for QUP, SDC, UIM, and debug roles.
