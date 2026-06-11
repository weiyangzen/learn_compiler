## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6375.c`
- Purpose: Qualcomm SM6375 TLMM pinctrl driver. It is almost entirely declarative: pin descriptors, mux-function tables, per-pin group metadata, and wakeirq routing, then a thin `platform_driver` that calls `msm_pinctrl_probe()`.
- Important symbols/config: `PINGROUP`, `SDC_PINGROUP`, and `UFS_RESET` encode register layout and bit positions for normal GPIOs, SDC pins, and UFS reset. `sm6375_pins[]` defines GPIO 0-155 plus special pins 156-163. `sm6375_groups[]` is the authoritative mux map. `sm6375_mpm_map[]` connects GPIOs to MPM wake IRQs. `sm6375_tlmm` sets `.ngpios = 157`.
- Dependencies: Linux platform/of/module infrastructure and Qualcomm shared core in `pinctrl-msm.h`; the file relies on helper macros like `PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, and the generic `msm_pinctrl_probe()`.
- Integration role: binds to `qcom,sm6375-tlmm`, registers early via `arch_initcall`, and supplies the SoC-specific TLMM description consumed by the generic MSM pinctrl core and DT pinctrl clients.
- Risks: this is large, hand-maintained table code, so off-by-one and copy/paste mistakes are the main failure mode. There are visible repeated group entries such as `nav_pps_groups`, `qup12_groups`, and `qup14_groups`; they may be intentional for multi-signal placement, but they make review harder. Many group indices are explicit dummy entries to preserve index alignment, so edits must keep pin/group numbering synchronized.
- Study notes: compare `gpio_groups[]`, `sm6375_functions[]`, and `sm6375_groups[]` together; the file’s real behavior is the intersection of those three tables, not the enum alone.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm7150.c`
- Purpose: SM7150 TLMM driver with tile-aware register description. It maps pads, mux functions, wake IRQs, and a small amount of SoC-specific interrupt behavior into the common MSM pinctrl framework.
- Important symbols/config: `sm7150_tiles[]` and the `NORTH/SOUTH/WEST` enum introduce tiled addressing metadata carried in each `PINGROUP`. `SDC_QDSD_PINGROUP` and `UFS_RESET` handle special non-GPIO pins. `sm7150_tlmm` enables `.wakeirq_dual_edge_errata = true` and sets `.tiles`/`.ntiles`.
- Dependencies: `pinctrl-msm.h` for the common Qualcomm core and `linux/pinctrl/pinctrl.h` for pinctrl definitions. The driver also uses `msm_pinctrl_dev_pm_ops`, so suspend/resume behavior is delegated to the shared MSM implementation.
- Integration role: matches `qcom,sm7150-tlmm`, registers a normal `platform_driver`, and passes all SoC data to `msm_pinctrl_probe()`. DT users depend on the exact function/group naming in this file.
- Risks: many pins are heavily oversubscribed, for example `gpio63` is shared across `tsif1_en`, `mdp_vsync0..3`, `tgu_ch0`, and `qdss_cti`; board DTS must choose mutually compatible functions. The dual-edge wakeirq errata flag means interrupt semantics are hardware-sensitive. As with other TLMM files, repeated names in group arrays and dense designated initializers make accidental drift easy.
- Study notes: the tile field is the main difference from simpler TLMM drivers; when tracing register offsets, look at both group index and `.tile`, not only `REG_SIZE * id`.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8150.c`
- Purpose: SM8150 TLMM driver for a larger four-tile pin controller. It describes 175 GPIO-numbered pads plus special UFS/SDC pins and exports them through the common MSM pinctrl core.
- Important symbols/config: `sm8150_tiles[]` introduces `NORTH/SOUTH/EAST/WEST`. `PINGROUP` assigns per-pin register offsets and tile ownership. `sm8150_pdc_map[]` provides wake routing, and `sm8150_pinctrl` enables `.wakeirq_dual_edge_errata = true`.
- Dependencies: standard Linux module/platform/of APIs plus `pinctrl-msm.h`. The file relies on generic MSM helpers for probe and all runtime register programming.
- Integration role: binds to `qcom,sm8150-pinctrl`, exposes the SoC mux catalog to DT, and lets the shared MSM driver implement the actual pinctrl/gpio/irq behavior.
- Risks: some tables visibly contain duplicate entries, such as repeated names in `nav_pps_groups` and `qdss_cti_groups`, and `sm8150_pdc_map[]` maps some GPIOs to multiple wakeirq IDs (`39`, `51`, `88`, `144`), which is likely intentional hardware modeling but is easy to break if edited casually. The file also mixes many overlapping debug, DDR, and peripheral muxes on the same pins, so DTS conflicts are easy.
- Study notes: the `sm8150_functions[]` array is the externally visible function namespace; when reading a pin’s capabilities, cross-check its entry in `sm8150_groups[]` against the corresponding `*_groups[]` array to see whether the function is globally defined or actually reachable on that pad.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8250-lpass-lpi.c`
- Purpose: SM8250 LPASS LPI pinctrl driver for the low-power audio island, separate from TLMM. It models a small audio-focused GPIO block with SoundWire, DMIC, and I2S muxing.
- Important symbols/config: `enum lpass_lpi_functions`, `sm8250_lpi_pins[]`, `sm8250_groups[]`, and `sm8250_functions[]`. `LPI_PINGROUP()` encodes per-pin register/slew metadata; several groups use `LPI_NO_SLEW`, indicating fixed or unsupported slew control on those pads.
- Dependencies: `pinctrl-lpass-lpi.h` provides the LPASS-specific data structures, macros, and the shared `lpi_pinctrl_probe()` / `lpi_pinctrl_remove()` entry points. Linux GPIO/platform/module headers provide the driver shell.
- Integration role: matches `qcom,sm8250-lpass-lpi-pinctrl`; the `of_match` table passes `sm8250_lpi_data` through `.data`, so the generic LPASS-LPI core can reuse the same probe logic across SoCs.
- Risks: the bank is tiny and highly multiplexed, so functional conflicts are common by design: the same pins are reused for SoundWire, quad MI2S, DMIC, and I2S. Because everything is table-driven, wrong offset or function-slot ordering in one `LPI_PINGROUP` silently changes runtime mux behavior.
- Study notes: this file is much narrower than TLMM drivers; the key abstraction is “audio signal routing,” not general-purpose GPIO coverage.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8250.c`
- Purpose: SM8250 TLMM driver with tiled GPIO banks and explicit eGPIO support. It defines the main SoC pinctrl state machine for normal GPIOs plus SDC/UFS special pads.
- Important symbols/config: `sm8250_tiles[]`, `PINGROUP`, `SDC_PINGROUP`, `UFS_RESET`, `sm8250_groups[]`, and `sm8250_pinctrl`. The macro includes `.egpio_enable`/`.egpio_present`, and the SoC data sets `.egpio_func = 9`, so mux slot ordering matters for eGPIO-capable pads.
- Dependencies: Linux platform/of/module APIs and the common Qualcomm core in `pinctrl-msm.h`.
- Integration role: binds to `qcom,sm8250-pinctrl`, exports three tile names, wakeirq routing, and eGPIO metadata to the shared MSM pinctrl implementation.
- Risks: there is a visible numbering inconsistency at the end of the pin table. `sm8250_pins[]` names pin 180 as `SDC2_CLK`, 181 as `SDC2_CMD`, 182 as `SDC2_DATA`, and 183 as `UFS_RESET`, but the auxiliary pin arrays declare `ufs_reset_pins[] = { 180 }`, `sdc2_clk_pins[] = { 181 }`, `sdc2_cmd_pins[] = { 182 }`, `sdc2_data_pins[] = { 183 }`, and `sm8250_groups[]` assigns group 180 to `UFS_RESET`. That mismatch is directly visible and is the highest-value thing to verify against hardware bindings or adjacent revisions. More generally, the qdss/eGPIO tables are dense and repetitive, so maintenance risk is high.
- Study notes: unlike older files, this one uses eGPIO-capable pads 146-179 as a distinct design concern; if behavior looks odd on high-numbered pads, check both the normal mux table and the eGPIO slot.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8350.c`
- Purpose: SM8350 TLMM driver. It follows the same declarative MSM TLMM pattern but without tile metadata, describing GPIOs, mux functions, special SDC/UFS pins, and wake IRQ wiring.
- Important symbols/config: `PINGROUP`, `SDC_PINGROUP`, `UFS_RESET`, `sm8350_pins[]`, `sm8350_groups[]`, `sm8350_functions[]`, and `sm8350_pdc_map[]`. Function space is broad: QUP/I3C, QSPI, MI2S, UIM, QLINK, GRFC, debug, and display-related signals all coexist in one table.
- Dependencies: common Linux driver headers plus `pinctrl-msm.h`; runtime behavior is still handled by `msm_pinctrl_probe()`.
- Integration role: matches `qcom,sm8350-tlmm` and publishes the SoC description through `sm8350_tlmm` to the generic Qualcomm pinctrl code.
- Risks: `cci_timer` is collapsed into one function family spanning several pins rather than distinct `cci_timer0..4` enums, so readers have to rely on `cci_timer_groups[]` and group positions instead of function-name suffixes. Large contiguous dummy/passthrough areas near the end of `sm8350_groups[]` mean index preservation is critical. Several pins expose overlapping debug/test and production functions, increasing DTS conflict risk.
- Study notes: if comparing with SM8250/SM7150, the structure is simpler because there is no tile field, but the mux namespace is broader and includes modem-oriented GRFC/QLINK routing that is absent in smaller SoCs.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8450-lpass-lpi.c`
- Purpose: SM8450 LPASS LPI pinctrl driver. It extends the LPASS-LPI pattern to a larger audio pin bank with more DMIC/I2S channels, dual WSA SoundWire paths, slimbus, and external master clock options.
- Important symbols/config: `sm8450_lpi_pins[]` defines 23 audio GPIOs. `sm8450_groups[]` uses `LPI_PINGROUP()` with explicit register offsets or `LPI_NO_SLEW`. New function families include `dmic4_*`, `i2s3_*`, `i2s4_*`, `wsa2_swr_*`, `slimbus_*`, and `ext_mclk1_[a-e]`.
- Dependencies: `pinctrl-lpass-lpi.h` and the shared LPASS-LPI probe/remove helpers, plus standard Linux platform/module/gpio headers.
- Integration role: matches `qcom,sm8450-lpass-lpi-pinctrl`; like the SM8250 LPASS file, the real driver logic is generic and SoC differences are passed through `sm8450_lpi_data`.
- Risks: this bank is even more multiplexed than SM8250 LPASS. Several pins simultaneously host SoundWire, I2S, quad-MI2S, slimbus, or external clock roles, so board-level function selection must be exact. The scattered `ext_mclk1_*` variants are easy to miss because they are not grouped on adjacent pads.
- Study notes: compare it with `pinctrl-sm8250-lpass-lpi.c` to see the evolution of the LPASS-LPI schema; the shared architecture is the same, but SM8450 adds more channels and more “clock export” alternatives.
