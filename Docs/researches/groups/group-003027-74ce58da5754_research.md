## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-mdm9607.c`
- SoC-specific TLMM description for MDM9607. It defines 80 GPIO-capable pins plus 12 fixed SD/QDSD pads, then hands all behavior to the generic `msm_pinctrl_probe()`.
- Key data is table-driven: `mdm9607_pins[]`, `enum mdm9607_functions`, `mdm9607_functions[]`, and `mdm9607_groups[]`. `PINGROUP()` encodes a 0x1000-per-pin register stride and common TLMM bit layout; `SDC_PINGROUP()` models non-GPIO SD/QDSD pads with only pull/drive control.
- Dependencies are the generic Qualcomm backend in `pinctrl-msm.h`/`pinctrl-msm.c` plus Linux platform/OF plumbing. Integration point is `mdm9607_pinctrl` with `.ngpios = 80` and OF match `"qcom,mdm9607-tlmm"`.
- Risks are mostly data quality risks: the mux space is large and handwritten, `_` placeholders depend on the sentinel `msm_mux__`, and SD/QDSD groups have no GPIO/IRQ semantics. Any wrong group/function/register entry becomes a runtime hardware bug rather than a compile-time failure.
- Study note: this file is a good example of the common Qualcomm pattern where almost all SoC-specific logic is declarative, with the generic backend supplying muxing, pinconf, GPIO, and IRQ behavior.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-mdm9615.c`
- SoC-specific TLMM driver for MDM9615 with 88 GPIO pins and a relatively small mux surface: GSBI, SDC2, audio, LCDC, and `ps_hold`.
- `PINGROUP()` here differs from newer TLMM layouts: register spacing is `0x10 * id`, interrupt target routing uses a separate `intr_target_reg`, `intr_ack_high = 1`, and interrupt detection width is 1 bit. That matters because the generic backend will fall back to software-emulated dual-edge handling.
- Function registration is intentionally sparse. `enum mdm9615_functions` includes `msm_mux_NA`, and most groups are `PINGROUP(..., NA, ...)`, meaning the driver exposes many GPIO-only pads while only a handful of alternate functions are actually modeled.
- Integration is minimal: `mdm9615_pinctrl` sets `.ngpios = 88`, `mdm9615_pinctrl_probe()` delegates to `msm_pinctrl_probe()`, and OF binding is `"qcom,mdm9615-pinctrl"`.
- Risks: the many `NA` entries make the file easy to keep incomplete without obvious errors; there is no wakeirq map; and any consumer expecting unsupported muxes will simply have no representation here. Study note: compare this with newer SoCs to see how older TLMM blocks used separate interrupt target registers.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-milos-lpass-lpi.c`
- Variant description for the Milos LPASS LPI pinctrl block, not the main TLMM. It models a small 23-pin audio-focused GPIO domain for DMIC, I2S, SoundWire, Slimbus, and external master clocks.
- Main symbols are `enum lpass_lpi_functions`, `milos_lpi_pins[]`, `milos_groups[]`, and `milos_functions[]`. `LPI_PINGROUP()` entries define per-pin function options and slew metadata; several pins use `LPI_NO_SLEW`.
- The file depends on `pinctrl-lpass-lpi.h` and its generic `lpi_pinctrl_probe()` / `lpi_pinctrl_remove()`. Integration is via `.data = &milos_lpi_data` in the OF match table for `"qcom,milos-lpass-lpi-pinctrl"`.
- A notable implementation detail is the comment that `gpio15` through `gpio18` “do not really exist”, yet dummy groups are still present to preserve numbering. That implies the generic LPASS-LPI layer must tolerate logical slots with no meaningful hardware use.
- Risks are overlap-heavy mux assignments and numbering assumptions. Study note: this file is structurally similar to TLMM data files, but the backend contract is different and much narrower.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-milos.c`
- Full TLMM description for the Milos SoC. It covers 167 GPIO-style pads, one `UFS_RESET` pad, and three dedicated SDC2 pads, then plugs them into the generic Qualcomm TLMM backend.
- `PINGROUP()` is richer than older SoCs: besides standard mux/pull/drive/IRQ fields, it programs `i2c_pull_bit`, eGPIO ownership bits (`egpio_enable`, `egpio_present`), and wakeup routing bits. `UFS_RESET()` and `SDC_QDSD_PINGROUP()` define special non-mux pads.
- Core declarative objects are `enum milos_functions`, many `*_groups[]` arrays, `milos_functions[]`, `milos_groups[]`, and `milos_pdc_map[]`. `milos_tlmm` sets `.ngpios = 168`, `.wakeirq_map`, and `.egpio_func = 11`, which the generic backend uses for wake IRQ delegation and eGPIO ownership semantics.
- Integration role: OF match `"qcom,milos-tlmm"`, platform probe wrapper, and no custom runtime logic beyond the generic backend. The designated-index `milos_groups[]` table deliberately keeps group indices aligned with pin indices, including dummy entries.
- Risks are concentrated in table correctness: huge mux maps, dummy groups, special non-GPIO pads, and an extensive wakeirq map all need to exactly match hardware. Study note: this is the best example in the set of a modern TLMM description exercising wake IRQs and eGPIO support.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm.c`
- Generic Qualcomm TLMM backend implementing pinctrl, pinmux, pinconf, GPIO, IRQ, wake IRQ bridging, suspend/resume hooks, and `ps_hold` restart/poweroff support. All SoC files in this subset are mostly data providers for this engine.
- `struct msm_pinctrl` is the central runtime state: it stores the registered pinctrl/gpio objects, parent IRQ, register bases, SoC metadata, and bitmaps for enabled IRQs, dual-edge emulation, wake-IRQ-skipped lines, mux-disabled IRQs, and pins that have ever been used as GPIO.
- Important behavior:
  - `msm_pinmux_set_mux()` finds the requested function index, disables GPIO IRQ delivery when muxing away, avoids first-use output glitches by mirroring input state before switching to GPIO, and handles eGPIO ownership specially.
  - `msm_config_group_get/set()` maps generic pinconf params to TLMM register fields, including special I2C pull-up handling and the intentionally historical `PIN_CONFIG_INPUT_ENABLE` behavior that actually disables output.
  - GPIO IRQ code supports both native and software dual-edge handling, wake-parent delegation via `skip_wake_irqs`, and optional interrupt routing through SCM calls for compatible hardware.
- Integration role: `msm_pinctrl_probe()` maps resources, registers pinctrl and generic pinfunctions, initializes the gpiochip/irqchip, installs optional `ps_hold` reboot/poweroff hooks, and exports `msm_pinctrl_dev_pm_ops`.
- Risks: this file assumes SoC tables are exact; wrong bit positions or function indices produce silent hardware misbehavior. The dual-edge retry loops can still fail, `MAX_NR_GPIO` caps supported GPIOs at 300, and the SCM interrupt-routing path only uses `phys_base[0]`. Study note: understanding this file is prerequisite to reading any Qualcomm per-SoC pinctrl data file.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm.h`
- Shared contract between SoC-specific TLMM description files and the generic backend. It provides function-definition macros and the data structures the backend consumes.
- `MSM_PIN_FUNCTION()` and `MSM_GPIO_PIN_FUNCTION()` are the key convenience macros: they build `struct pinfunction` entries from `fname##_groups` arrays and enum indices. Similar macros exist for APQ/IPQ/QCA variants.
- `struct msm_pingroup` defines the per-group hardware description: pin list, supported mux functions, register offsets, mux/pull/drive/open-drain/output bits, IRQ routing bits, wakeup capability bits, and optional eGPIO metadata. The block comment is effectively the ABI for all Qualcomm TLMM table files.
- `struct msm_pinctrl_soc_data` aggregates the SoC’s pins, functions, groups, GPIO count, tile layout, reserved GPIOs, wakeirq map, pull/keeper quirks, and function-number conventions such as `gpio_func` and `egpio_func`.
- Risks/study notes: the header exposes many implicit defaults, so omitted fields matter; bitfield widths constrain what SoC tables can encode; and the comment on `funcs` says “indices into the groups list”, which reads like a documentation mistake since the backend compares them against function enum values.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8226.c`
- TLMM description for MSM8226 with 117 GPIO-capable groups plus 6 dedicated SDC pad descriptors. The file is intentionally partial: the comment explicitly says the rest of the functions and pingroup entries still need to be added.
- `PINGROUP()` encodes an 8-function mux space with the older `0x1000 + 0x10 * id` layout and standard 2-bit interrupt detection. `SDC_PINGROUP()` covers the two SD controllers as fixed pads with only pull/drive settings.
- Important symbols are `enum msm8226_functions`, the `*_groups[]` arrays for BLSP/camera/audio/WLAN, `msm8226_groups[]`, and `msm8226_mpm_map[]`. `MSM_GPIO_PIN_FUNCTION(gpio)` is registered alongside the smaller set of alternate functions.
- Integration role: `msm8226_pinctrl` sets `.ngpios = 117` and a wakeirq map, then probe delegates to the generic `msm_pinctrl_probe()`. OF binding is `"qcom,msm8226-pinctrl"`.
- Risks are obvious from the source: the mux model is incomplete, many GPIOs are `NA` only, and consumers needing unmodeled functions cannot be represented. Study note: this file shows the minimal data needed to get a partially useful Qualcomm TLMM driver upstream.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8660.c`
- Legacy TLMM description for MSM8660 with 173 GPIO pingroups plus SDC3/SDC4 dedicated pads. The mux model is bus-centric: GSBI, EBI2, LCDC, HDMI, I2S/MI2S/PCM, USB FS, SDC, TSIF, and debug clocks.
- `PINGROUP()` reflects older hardware: separate `intr_target_reg`, `intr_ack_high = 1`, and `intr_detection_width = 1`. That means the generic backend’s software dual-edge logic is relevant here. `SDC_PINGROUP()` uses fixed control registers for SDC3/4.
- Declarative content includes a large `enum msm8660_functions`, `*_groups[]` arrays, `msm8660_functions[]`, and `msm8660_groups[]`. Some functions such as `gsbi1_spi_cs1_n` / `cs2a_n` / `cs2b_n` / `cs3_n` have empty group arrays, so they exist symbolically but have no routable pads in this file.
- Integration is standard: `msm8660_pinctrl` provides `.ngpios = 173`, probe forwards to `msm_pinctrl_probe()`, and OF match is `"qcom,msm8660-pinctrl"`.
- Risks: very large legacy mux surfaces are easy to misencode, empty function-group arrays may surprise consumers, and no wakeirq map is provided. Study note: this file is useful for comparing how older Qualcomm TLMM hardware differed in interrupt routing and bus multiplexing style.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8909.c`
- TLMM description for MSM8909 with 113 GPIO groups and 12 dedicated SDC/QDSD pads. It models a broad mix of low-end modem, audio, camera, BLSP, UIM, WCSS, QDSS, and analog test signals.
- `PINGROUP()` uses a `REG_SIZE` stride of `0x1000` and a 10-function mux table; `SDC_QDSD_PINGROUP()` handles the non-GPIO SD/QDSD pads. The function enum is extensive and includes many debug/atest and power-state signals.
- Important data objects are the large set of `*_groups[]` arrays, `msm8909_functions[]`, `msm8909_groups[]`, and `msm8909_mpm_map[]`. `msm8909_pinctrl` sets `.ngpios = 113` and provides a wakeirq map for the generic wake-parent path.
- Integration is conventional: OF match `"qcom,msm8909-tlmm"`, probe wrapper calling `msm_pinctrl_probe()`, and no custom runtime code beyond the data tables.
- Risks: this is heavily table-driven and easy to get wrong; several pins have many mutually exclusive debug/test roles; and there is at least one visible oddity in the data (`ebi2_lcd_groups[]` repeats `"gpio24"`). Study note: compare this with `pinctrl-mdm9607.c` to see how related low-end Qualcomm TLMM descriptions vary mainly in mux inventory, not backend mechanics.
