## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5018.c`
- Purpose: table-driven TLMM pinctrl driver for the IPQ5018 SoC, exposing 47 GPIO-capable pins plus per-pin mux, pull, drive-strength, OE, and interrupt metadata to the Qualcomm MSM pinctrl core.
- Important symbols/configuration: `PINGROUP()` hardcodes the newer Qualcomm TLMM register layout with `REG_SIZE 0x1000`; `enum ipq5018_functions` is the mux ID source for `MSM_PIN_FUNCTION()` entries; `ipq5018_groups[]` is the authoritative pin-to-function mux matrix; `ipq5018_pinctrl` sets `ngpios = 47`.
- Dependencies/integration: depends on `pinctrl-msm.h` macros/structs and delegates all runtime behavior to `msm_pinctrl_probe()`. Device-tree binding is `qcom,ipq5018-tlmm`; registration is via `arch_initcall`.
- Risks: correctness is entirely data-table driven, so enum/function/group ordering must stay synchronized. Several group lists contain duplicate pin strings (for example `audio_rxmclk_groups`, `audio_txmclk_groups`), which is visible data duplication and easy to mishandle in future edits. `_` dummy mux slots rely on the trailing `msm_mux__` sentinel.
- Study notes: low GPIO count, strong emphasis on BLSP, QDSS, PCIe wake/clk, audio, WCI/XFEM, and SDC/QSPI multiplexing. This file is a good baseline for the “modern Qualcomm TLMM” pattern used by later IPQ drivers.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5210.c`
- Purpose: TLMM pinctrl description for IPQ5210 with 54 GPIOs and a broad mux set spanning QUP serial engines, PON/GPN optics pins, PCIe, audio clocks, QDSS, PWM, and SD/QSPI.
- Important symbols/configuration: `PINGROUP()` matches the same `REG_SIZE 0x1000` TLMM layout as other recent Qualcomm drivers; `enum ipq5210_functions` defines a large mux namespace including `qup_se*`, `pon_*`, `gpn_*`, `qrng_rosc*`; `ipq5210_groups[]` uses designated indices `[0] ... [53]`, making group ID equal to GPIO number.
- Dependencies/integration: uses `pinctrl-msm.h` and `msm_pinctrl_probe()`. Bound through `qcom,ipq5210-tlmm`; module is a plain platform driver initialized at arch init.
- Risks: heavy pin sharing between storage (`sdc_*`, `qspi_*`), QUP, QDSS, LEDs, and optical/PHY signals means small table mistakes can silently reroute board-critical signals. Empty group entries (`[24]`, `[25]`, `[29]`, `[32]`) look intentional but are easy to break if IDs are compacted.
- Study notes: compared with older IPQ parts this one is more QUP-centric and optics-oriented; the repeated `*_mclk_in/out*` pairs show the driver models input/output clock roles as separate mux functions even when they share one pin.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5332.c`
- Purpose: pinctrl/TLMM description for IPQ5332 with 53 GPIOs and multiplexing for BLSP buses, PCIe0/1/2, audio primary/secondary paths, QDSS A/B trace lanes, WCI/XFEM, WSI, and PTA/debug signals.
- Important symbols/configuration: `PINGROUP()` again uses the standard recent TLMM offsets and per-pin interrupt metadata; `enum ipq5332_functions` includes multiple closely related function names (`audio_pri`, `audio_pri0`, `audio_pri1`, etc.) that map different clock/data roles; `ipq5332_pinctrl` declares `ngpios = 53`.
- Dependencies/integration: built on `pinctrl-msm.h`, hooked into the kernel through `msm_pinctrl_probe()`, DT compatible `qcom,ipq5332-tlmm`.
- Risks: several function-group arrays visibly duplicate the same GPIO name twice (`audio_pri0_groups`, `audio_pri1_groups`, `audio_sec0_groups`, `audio_sec1_groups`), so consumers of those arrays must tolerate duplicates. The mux table is dense around GPIOs 29-52, where audio, BLSP, PCIe, WSI, and QDSS overlap.
- Study notes: this part splits trace lanes into two distinct banks (`qdss_tracedata_a` on mid pins, `qdss_tracedata_b` on higher pins) and mixes wireless coexistence pins (`wci_*`, `xfem`, `pta`) directly into the TLMM matrix.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5424.c`
- Purpose: TLMM driver data for IPQ5424, covering 50 GPIOs with SPI/I2C/UART, multiple PCIe ports, audio, MAC/MDIO/MDC, PTA/WCI/WSI, and QDSS debug routing.
- Important symbols/configuration: `enum ipq5424_functions` uses some uppercase-like mux names (`PTA0_0`, `PTA10`, `PTA11`) that must match `MSM_PIN_FUNCTION()` and `PINGROUP()` token pasting exactly; `ipq5424_groups[]` contains intentional empty slots for several GPIO numbers; `ipq5424_pinctrl.ngpios = 50`.
- Dependencies/integration: standard Qualcomm MSM pinctrl stack via `pinctrl-msm.h` and `msm_pinctrl_probe()`, compatible `qcom,ipq5424-tlmm`.
- Risks: this file has many “near-duplicate” names (`spi1`, `spi10`, `spi11`, `PTA10`, `PTA11`) that are easy to confuse during maintenance. Repeated group entries for `audio_pri0`, `audio_pri1`, `audio_sec0`, `audio_sec1` are another consistency hazard.
- Study notes: compared with IPQ5332, this SoC is slightly more PCIe-heavy and more compact; empty `PINGROUP()` entries preserve GPIO numbering rather than implying missing pins in the descriptor array.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq6018.c`
- Purpose: large IPQ6018 TLMM description with 80 GPIOs, covering QPIC NAND pins, multiple BLSP instances, LPASS audio/PCM/PDM wiring, PCIe, QDSS trace banks A/B, PTA/WCI, SD-card signals, and misc debug/test hooks.
- Important symbols/configuration: `PINGROUP()` follows the standard recent TLMM register model; `enum ipq6018_functions` is large and granular (`pwm00`..`pwm33`, `mac00`..`mac21`, `tx_swrm*`, `rx_swrm*`); `ipq6018_groups[]` maps every GPIO 0-79; `ipq6018_pinctrl.ngpios = 80`.
- Dependencies/integration: uses `pinctrl-msm.h` and `msm_pinctrl_probe()`, DT compatible `qcom,ipq6018-pinctrl`.
- Risks: GPIO0-17 are dominated by `qpic_pad`, so storage/debug/mac functions are tightly interleaved there; later GPIOs also multiplex BLSP and QDSS heavily. The function namespace is broad enough that rename or reorder mistakes would be hard to spot in review.
- Study notes: this file is a good example of Qualcomm’s high-fanout mux style on networking SoCs: early pins for flash/boot/debug, middle pins for audio/peripherals, late pins for ethernet/PTA/QDSS. It also shows the split between generic GPIO groups and fixed-function SDC/QPIC-style use without separate non-GPIO pingroups.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq8064.c`
- Purpose: older-generation IPQ8064 pinctrl driver with 69 GPIO groups plus dedicated SDC3 pins, using a legacy register layout and function namespace distinct from newer MSM TLMM drivers.
- Important symbols/configuration: `PINGROUP()` uses 0x10 register spacing and an explicit `intr_target_reg`; `SDC_PINGROUP()` creates non-GPIO pin groups for `sdc3_clk/cmd/data`; `enum ipq8064_functions` uses `IPQ_MUX_*` IDs with `IPQ_MUX_NA` placeholders; `NUM_GPIO_PINGROUPS` is 69 while total pins are 72 because pins 69-71 are fixed SDC3.
- Dependencies/integration: still plugs into `msm_pinctrl_probe()`, but via older `IPQ_PIN_FUNCTION()`/`IPQ_MUX_*` conventions from `pinctrl-msm.h`. Compatible string is `qcom,ipq8064-pinctrl`.
- Risks: this file does not follow the newer `REG_SIZE`-per-pin pattern, so copying data from later IPQ drivers would be wrong. `NA` placeholders are semantically important, and SDC3 groups are special-case descriptors with no muxing/interrupt support.
- Study notes: useful contrast case for ABI/register-layout evolution. It mixes networking-centric muxes (`rgmii2`, PCIe power/reset lines, NSS SPI) with older GSBI blocks and explicitly models non-GPIO SDC pins.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq8074.c`
- Purpose: IPQ8074 TLMM data for 70 GPIOs, combining QPIC flash, multiple BLSP engines, audio/PCM, QDSS trace banks, PCIe0/1, LEDs/PWM, LDO control, and wireless coexistence signals.
- Important symbols/configuration: `enum ipq8074_functions` includes both “whole bus” muxes (`blsp3_spi`) and per-chip-select variants (`blsp3_spi0`..`spi3`), plus `wci2a`..`wci2d`; `ipq8074_groups[]` preserves one group per GPIO 0-69; `ipq8074_pinctrl.ngpios = 70`.
- Dependencies/integration: standard MSM pinctrl hookup through `msm_pinctrl_probe()` and compatible `qcom,ipq8074-pinctrl`.
- Risks: there is substantial overlap between QPIC, BLSP5, MAC sideband, QDSS CTI, and coexistence functions on low GPIOs, so incorrect mux selection can affect boot flash or radio wiring. The many similarly named `mac*_sa*` and `wci2*` functions are easy to misread.
- Study notes: the table shows a clear split: low pins are flash/trace/coexistence heavy, mid pins are audio/serial, high pins are PCIe/PTA/clock/debug. It is structurally close to `ipq6018` but with different peripheral mix and fewer pins.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq9574.c`
- Purpose: TLMM driver data for IPQ9574 with 65 GPIOs, focused on SD/QSPI, BLSP1-5, audio primary/secondary/PDM, PCIe0-3, QDSS trace/CTI, MAC/WCI/PTA/CXC, and limited debug/test muxes.
- Important symbols/configuration: `ipq9574_groups[]` uses the standard recent `PINGROUP()` layout; `ipq9574_reserved_gpios[] = { 59, -1 }` reserves GPIO59 for QFPROM LDO control; `ipq9574_pinctrl` publishes `.reserved_gpios` and `ngpios = 65`.
- Dependencies/integration: depends on the common Qualcomm MSM pinctrl core; compatible `qcom,ipq9574-tlmm`.
- Risks: clients must respect the reserved GPIO list or risk interfering with QFPROM/LDO behavior. Low GPIOs multiplex SD and QSPI; upper GPIOs multiplex audio, BLSP1 SPI, PTA, PRNG, and trace, so board DTS pinmux choices are dense and conflict-prone.
- Study notes: unlike most other IPQ files here, this one explicitly uses the `reserved_gpios` facility. It is also more compact in naming, using shared mux names like `pwm` and `pta` rather than many numbered variants.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-kaanapali.c`
- Purpose: very large TLMM description for the Kaanapali SoC, modeling 218 GPIO groups plus dedicated `UFS_RESET` and `SDC2_*` pins, with support for regular GPIO muxing, eGPIO mode, wake IRQ routing, and a broad peripheral/display/camera/debug pin matrix.
- Important symbols/configuration: `PINGROUP()` exposes 12 mux slots and adds eGPIO fields plus wakeup-specific interrupt bits; `SDC_QDSD_PINGROUP()` and `UFS_RESET()` define special non-standard pin groups; `kaanapali_groups[]` uses designated indices for every pin and intentionally includes dummy groups to keep pin/group IDs aligned; `kaanapali_pdc_map[]` provides explicit GPIO-to-PDC wakeirq mappings; `kaanapali_tlmm.egpio_func = 11`.
- Dependencies/integration: uses `pinctrl-msm.h`/`msm_pinctrl_probe()` plus `wakeirq_map` support from the MSM pinctrl core. Compatible string is `qcom,kaanapali-tlmm`.
- Risks: this file is almost entirely declarative data, but the scale makes it fragile: dummy groups, eGPIO-only groups, wakeirq mappings, and special UFS/SDC pins all have to stay index-synchronized. Many pins expose both normal GPIO and `egpio` mode, which is a semantic distinction specific to this SoC family.
- Study notes: this is the richest example in the set for advanced TLMM features. It demonstrates how Qualcomm encodes eGPIO presence, fixed-function non-GPIO pads, and external wake routing in the same driver without custom probe logic.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-lpass-lpi.c`
- Purpose: generic LPASS LPI pinctrl+GPIO implementation used by LPASS/LPI variant drivers, handling muxing, generic pinconf, optional slew-rate control, GPIO operations, clock enablement, and pinctrl registration.
- Important symbols/configuration: `struct lpi_pinctrl` holds MMIO bases, two optional clocks (`core`, `audio`), a mutex, and an `ever_gpio` bitmap; `lpi_gpio_read()/write()` abstract per-pin register access and optionally use predefined pin offsets; `lpi_gpio_set_mux()` contains glitch-avoidance logic when first switching a pin into GPIO-output mode; `lpi_config_set()` implements pull/bias, drive strength, output level, and slew rate; `lpi_pinctrl_probe()` wires up pinctrl ops, gpiochip ops, resources, and clocks.
- Dependencies/integration: relies on the generic Linux pinctrl/pinconf/pinmux/gpio frameworks plus variant data from `pinctrl-lpass-lpi.h`. Variant-specific drivers are expected to supply `of_match` data and call `lpi_pinctrl_probe()/remove()`.
- Risks: `lpi_gpio_set()` and `lpi_gpio_direction_*()` route through `lpi_config_set()`, which defaults bias to “disable” and drive strength to `2`; setting only output level or direction therefore also rewrites other config fields. `PIN_CONFIG_INPUT_ENABLE` and `PIN_CONFIG_LEVEL` are both derived from the OE bit in `lpi_config_get()`, which is functional for direction checks but semantically coarse. Probe requires MMIO resource 1 unless `LPI_FLAG_SLEW_RATE_SAME_REG` is set.
- Study notes: the key runtime behavior is not table declaration but register mutation discipline. The first-time GPIO glitch prevention via `ever_gpio` is the most behaviorally important code path in the file.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-lpass-lpi.h`
- Purpose: shared LPASS LPI pinctrl definitions for variant drivers and the generic implementation in `pinctrl-lpass-lpi.c`.
- Important symbols/configuration: defines register offsets/masks (`LPI_GPIO_CFG_REG`, `LPI_GPIO_VALUE_REG`, pull/drive/OE masks), drive-strength conversion macro `LPI_GPIO_DS_TO_VAL(v)`, and construction macros `LPI_FUNCTION`, `LPI_PINGROUP`, `LPI_PINGROUP_OFFSET`. `struct lpi_pingroup`, `struct lpi_function`, and `struct lpi_pinctrl_variant_data` form the variant ABI.
- Dependencies/integration: includes `../core.h` for pinctrl core types and exposes `lpi_pinctrl_probe()` / `lpi_pinctrl_remove()` for variant platform drivers.
- Risks: `LPI_GPIO_DS_TO_VAL(v)` assumes even milliamp values in the supported hardware encoding; bad inputs would silently map poorly. The `LPI_FLAG_SLEW_RATE_SAME_REG` and `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET` flags materially change register addressing semantics, so variant data must set them correctly.
- Study notes: this header is the schema for all LPASS LPI variants. Understanding the macro-generated `funcs[]` ordering is important because `lpi_gpio_set_mux()` selects the mux by linear search over these arrays.
