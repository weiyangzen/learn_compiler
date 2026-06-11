## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8916.c`
- Purpose: Qualcomm TLMM/pinctrl description for `msm8916`; this file is mostly a static SoC database consumed by the shared `pinctrl-msm` core.
- Important symbols: `msm8916_pins` defines 122 GPIOs plus SDC/QDSD pins 122-133; `PINGROUP` encodes per-GPIO register layout at `0x1000 * id`; `SDC_PINGROUP` describes non-GPIO SD/eMMC-style pads with only pull/drive fields.
- Function/model tables: `enum msm8916_functions`, many `*_groups[]` arrays, `msm8916_functions[]`, and `msm8916_groups[]` together map mux names to legal pins and mux-slot order. `NUM_GPIO_PINGROUPS` is `122`, matching GPIO count.
- Dependencies: relies on `pinctrl-msm.h` macros/types (`MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, `PINCTRL_PINGROUP`, `msm_pinctrl_probe`) plus Linux platform/OF/module infrastructure.
- Integration role: `msm8916_pinctrl` is passed from `msm8916_pinctrl_probe()` into the generic Qualcomm pinctrl core; OF bind is `"qcom,msm8916-pinctrl"`.
- Risks/study notes: this is table-driven, so correctness depends on exact alignment between enum entries, group-name arrays, and `PINGROUP()` mux slot ordering. Many GPIOs are `NA`-heavy, and some multifunction pins overlap heavily (`qdss_*`, `atest_*`, BLSP), making copy/paste or off-by-one errors the main maintenance hazard.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8917.c`
- Purpose: newer Qualcomm pinctrl description for `msm8917`/`msm8937`, again as a static TLMM metadata file for the common core.
- Important symbols: `msm8917_pins` exposes 134 GPIOs plus SDC/QDSD pins 134-146, including `SDC1_RCLK`; `PINGROUP` uses the same `0x1000 * id` register stride as other later MSM parts; `msm8917_pinctrl.ngpios = 134`.
- Function/model tables: `enum msm8917_functions` is much broader than `msm8916`, adding many camera/audio/debug/WCSS/NFC/fingerprint-related muxes; `_groups[]` arrays and `msm8917_groups[]` encode per-pin alternatives. The placeholder enumerator/function token `msm_mux__` / `_` is used to fill unused mux slots.
- Dependencies: same shared dependency on `pinctrl-msm.h` and Linux platform driver registration; `MODULE_DEVICE_TABLE` is declared immediately after the OF match table.
- Integration role: compatible string is `"qcom,msm8917-pinctrl"`; `MODULE_DESCRIPTION` explicitly says `msm8917/msm8937`, so one table appears to serve both compatible hardware families via the same driver binding.
- Risks/study notes: the file is dense and copy/paste prone. Pay attention to naming consistency between enum tokens and `_groups[]` arrays, especially the CTI names (`qdss_cti_*`) and compound names like `atest_combodac_to_gpio_native`. Also note that many GPIOs `59-64`, `93`, `100+` are sparse or empty in `msm8917_groups[]`, which is normal but easy to misread as missing data.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8953.c`
- Purpose: TLMM database for `msm8953`, structurally similar to `msm8917` but with a different pad count and mux inventory.
- Important symbols: `msm8953_pins` lists 142 GPIOs plus external SD/QDSD pads; `PINGROUP` and `SDC_QDSD_PINGROUP` macros define shared per-group register metadata; `msm8953_pinctrl.ngpios = 142`.
- Function/model tables: `enum msm8953_functions` includes an unusually large `dac_calib0..25` set plus camera, NFC, WSA, WCSS, MI2S, and BLSP routes. `msm8953_functions[]` preserves the enum-to-function-table mapping expected by the core, while `msm8953_groups[]` provides the actual mux slot ordering per GPIO.
- Dependencies: shared Qualcomm pinctrl core via `pinctrl-msm.h`; standard OF/platform/module glue; OF match is only `"qcom,msm8953-pinctrl"`.
- Integration role: this file contributes only data and minimal probe/init boilerplate. The common core interprets the register offsets, pull/drive bits, mux bits, and IRQ wiring from `msm8953_groups[]`.
- Risks/study notes: there is a visible numbering oddity between the pin descriptions and later `qdsd_*`/`sdc*_*_pins` constants, so this file deserves careful review when tracing pad indices. More generally, this SoC has many overlapping audio/debug/calibration alternatives on the same pins, so verifying group arrays against `PINGROUP()` entries is the main reading task.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8960.c`
- Purpose: older-generation Qualcomm pinctrl description for `msm8960`, with a different TLMM register layout and interrupt register model than later parts.
- Important symbols: `msm8960_pins` defines 152 GPIOs plus SDC1/SDC3 pads; `PINGROUP` here uses `0x1000 + 0x10 * id` register spacing, adds `.intr_target_reg = 0x400 + 0x4 * id`, sets `.intr_ack_high = 1`, and uses `intr_detection_width = 1`, all of which differ from the later `0x1000 * id` style.
- Function/model tables: `enum msm8960_functions` focuses on GSBI, SSBI, HDMI, MI2S, TSIF, USB FS, VFE camera timers, SDC2/4/5, and related legacy block names. `msm8960_groups[]` uses `PINGROUP(... f1..f11)` with 12 mux choices per GPIO, more than the 10-choice newer layouts.
- Dependencies: same shared `pinctrl-msm.h` core, plus explicit include of `<linux/pinctrl/pinmux.h>`; OF/platform/module driver flow is standard.
- Integration role: `msm8960_pinctrl` conveys SoC-specific pin layout into the shared Qualcomm driver; compatible string is `"qcom,msm8960-pinctrl"`.
- Risks/study notes: do not generalize from later Qualcomm files when reading this one. The register geometry, interrupt target register, and function naming scheme (`gsbi*`, `ssbi*`, `vfe_camif_timer*`) are materially different. The large number of `NA` slots means the enum/table ordering is especially important.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8976.c`
- Purpose: pinctrl/TLMM database for `msm8976`, again using the modern Qualcomm shared-core pattern.
- Important symbols: `REG_BASE`/`REG_SIZE` feed the `PINGROUP` macro, making register addresses `REG_BASE + REG_SIZE * id`; `msm8976_pins` defines 145 GPIOs plus SDC1/SDC2/QDSD pads; `msm8976_pinctrl.ngpios = 145`.
- Function/model tables: `enum msm8976_functions` is smaller and more targeted than `msm8953`, covering BLSP, CCI, audio, WCSS, QDSS, WSA, SD, UIM, and modem-related muxes. The `_groups[]` arrays show several functions anchored on high GPIO numbers (`134+`) for BLSP5 and secondary MI2S blocks.
- Dependencies: shared `pinctrl-msm.h`; Linux module/OF/platform scaffolding; OF compatible `"qcom,msm8976-pinctrl"`.
- Integration role: `msm8976_groups[]` provides the per-pin mux option order, while the common core consumes pull/drive/mux/IRQ bit positions defined by the macros.
- Risks/study notes: this file uses the common “dummy” `NA` slot heavily, and several debug/audio signals share pins with WCSS or SDC3 (`gpio39-46`, `116-126`). There are also multiple similarly named SPI blocks (`blsp_spi5`, `blsp1_spi`, `blsp3_spi`, `blsp_spi8`), so following the exact group arrays matters.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8994.c`
- Purpose: high-end Qualcomm TLMM database for `msm8994`, also matching `"qcom,msm8992-pinctrl"` with the same driver data.
- Important symbols: `msm8994_pins` contains 146 GPIOs plus SDC1/2/3 pads; `PINGROUP` uses the older-style `0x1000 + 0x10 * id` layout with 12 mux slots per GPIO; `NUM_GPIO_PINGROUPS` is `146`.
- Function/model tables: `enum msm8994_functions` is extremely broad, covering BLSP1-12 serial blocks, many UIM variants, CCI, QDSS CTI/debug lines, multiple MI2S buses, PCIe, HDMI, TSIF, LTE/GPS/GSM signals, and SDC4. `msm8994_functions[]` and `msm8994_groups[]` are the central mux map.
- Dependencies: shared Qualcomm core and standard kernel platform driver framework; one driver serves two OF compatibles through `msm8994_pinctrl_of_match[]`.
- Integration role: purely declarative SoC data passed through `msm8994_pinctrl_probe()` into `msm_pinctrl_probe()`. The common core likely exports pinctrl, pinmux, and GPIO/IRQ behavior based on this metadata.
- Risks/study notes: this file has extensive overlap and aliasing, especially among BLSP, UIM, QDSS, and audio buses. Because it supports both `msm8992` and `msm8994` bindings without separate data structures, compatibility assumptions should be checked carefully. The older register-layout macro also differs from the later `0x1000 * id` family, so reuse across files is not mechanical.
