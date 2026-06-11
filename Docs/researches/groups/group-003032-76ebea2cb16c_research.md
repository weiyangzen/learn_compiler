## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx55.c`
- Purpose: Qualcomm SDX55 TLMM pinctrl description; it is almost entirely declarative and feeds `msm_pinctrl_probe()` with pin metadata, mux options, register offsets, and DT match data for `qcom,sdx55-pinctrl`.
- Important symbols/configuration: `PINGROUP` encodes the standard TLMM register stride (`REG_SIZE 0x1000`) and bit layout; `SDC_PINGROUP` handles non-GPIO SD card pins with fixed pull/drive fields; `sdx55_pins`, `sdx55_functions`, `sdx55_groups`, and `sdx55_pinctrl` are the core tables.
- Dependencies/integration: depends on `pinctrl-msm.h` macros/types (`PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, `msm_pinctrl_probe`) and Linux platform/OF registration; the driver is registered via `arch_initcall` and `module_exit`.
- Risks: the file is highly table-driven, so wrong group membership or wrong register/bit values silently misroute pins; `qdss_cti_groups` intentionally repeats pins, which is easy to misread during review; there is a visible hole at `sdx55_groups[108]` while special SDC groups start at `[109]`, which is worth double-checking because the comment claims group indices track pin descriptors.
- Study notes: `ngpios = 108` means only `GPIO_0..GPIO_107` are treated as GPIO-capable; there is no wakeirq map here, unlike newer Qualcomm files; many entries are `_` placeholders, so compare per-pin `PINGROUP(...)` rows rather than only the function group arrays.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx65.c`
- Purpose: SDX65 TLMM description, structurally similar to SDX55 but extended with a dedicated `UFS_RESET` pin group, a GPIO wakeirq/PDC map, and a different DT binding string `qcom,sdx65-tlmm`.
- Important symbols/configuration: `PINGROUP` uses `REG_BASE + REG_SIZE * id`; `SDC_QDSD_PINGROUP` describes SDC pins; `UFS_RESET` defines a GPIO-like output-only special pin; `sdx65_pdc_map` maps GPIO numbers to wake IRQ lines; `sdx65_pinctrl` sets `ngpios = 109`, which includes `UFS_RESET`.
- Dependencies/integration: same `pinctrl-msm.h` common layer as SDX55, but integration also depends on the wakeirq map being consumed correctly by the shared Qualcomm pinctrl core.
- Risks: manual wakeirq tables are fragile because a single wrong pair changes suspend/wakeup behavior; many mux options are duplicated across alternative pin locations, so reviewers need to correlate `*_groups[]` with per-pin `PINGROUP` rows; `REG_BASE` is currently `0x0`, so it is a cosmetic abstraction rather than a behavioral one.
- Study notes: compared with SDX55, this file adds `qlink2_*`, `sdc1_tb`, and more explicit atest character variants; the special pins are index-aligned here (`[108] = UFS_RESET`, `[109]..[112] = SDC1_*`), so this is a useful reference when checking other modem-family drivers.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx75.c`
- Purpose: SDX75 TLMM description for a larger pin bank (`GPIO_0..GPIO_132`) plus two SDC buses; it is the most feature-rich of the SDX modem files shown.
- Important symbols/configuration: `PINGROUP` now exposes `egpio_enable` and `egpio_present` bits and allows 11 mux entries instead of 10; `REG_BASE` is `0x100000`; `SDC_QDSD_PINGROUP` handles both `sdc1_*` and `sdc2_*`; `sdx75_pdc_map` is a large wakeirq map; `sdx75_pinctrl` sets `ngpios = 133`.
- Dependencies/integration: uses the same `pinctrl-msm.h` core, but the probe path is slightly newer: `of_device_get_match_data()` fetches the `msm_pinctrl_soc_data` from the OF match table, and probe fails with `-EINVAL` if no match data is present.
- Risks: this file packs many unrelated domains into one table set: Ethernet/RGMII/SGMII, multiple QUP instances, QLINK, QDSS, MI2S, SD card test pins; this increases the chance of copy/paste register or mux-order mistakes; the big wakeirq table is another review hotspot.
- Study notes: SDX75 is a good example of how newer Qualcomm TLMM descriptions evolve: more mux slots, explicit eGPIO fields, more test/debug muxes, and a larger non-GPIO tail (`SDC1_*` and `SDC2_*` groups at indices `133..139`).

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm4250-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for SM4250 audio/low-power I/O, not a TLMM block; it describes a small 27-pin audio-centric pinmux space.
- Important symbols/configuration: the key tables are `sm4250_lpi_pins`, `sm4250_groups`, `sm4250_functions`, and `sm4250_lpi_data`; `LPI_PINGROUP(...)` rows bind each pin index to a register offset/slew capability plus up to four muxes; `LPI_NO_SLEW` marks pins without programmable slew.
- Dependencies/integration: depends on `pinctrl-lpass-lpi.h` instead of `pinctrl-msm.h`, and integrates through generic `lpi_pinctrl_probe`/`lpi_pinctrl_remove`; OF match data selects `sm4250_lpi_data` for `qcom,sm4250-lpass-lpi-pinctrl`.
- Risks: the LPASS file is sparse rather than index-dense, so some pin IDs appear in `sm4250_lpi_pins` without a matching `LPI_PINGROUP` entry in the visible table; shared audio pins have several competing functions (`dmic`, `i2s`, `swr`, `ext_mclk`, `sync_out`), so board DT selections matter.
- Study notes: compared with TLMM drivers, this file is easier to read because it omits wakeirq maps and general-purpose GPIO metadata; focus on function overlap around pins `6..18` for digital audio routing and `19..26` for QUP/sync_out use.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm4450.c`
- Purpose: SM4450 TLMM description with 136 regular GPIO pins plus `UFS_RESET` and two SDC buses, exposed under `qcom,sm4450-tlmm`.
- Important symbols/configuration: `PINGROUP` includes `egpio_enable`/`egpio_present`; `UFS_RESET` and `SDC_QDSD_PINGROUP` describe the nonstandard pins; `sm4450_pdc_map` provides wakeirq routing; `sm4450_tlmm` sets `ngpios = 137`, so `UFS_RESET` is counted as GPIO-capable.
- Dependencies/integration: standard `pinctrl-msm.h` pipeline via `msm_pinctrl_probe`; OF match/driver registration are direct and do not use match data indirection.
- Risks: `QUP_I3C(...)` is defined but not used in the visible file, while I3C-related mux names (`ibi_i3c_qup0`, `ibi_i3c_qup1`) do appear; if special I3C electrical/programming state is required, it is not represented here; otherwise the usual table-maintenance risks apply, especially for wakeirq entries and `phase_flag` fan-out.
- Study notes: this file mixes camera (`cci_*`, `cam_mclk`), display sync, QUP, USB test, nav, and debug functions in a relatively compact mux list; the per-pin `PINGROUP` rows are the fastest way to see actual alternates because the standalone `*_groups[]` arrays are broad and repetitive.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6115-lpass-lpi.c`
- Purpose: SM6115 LPASS LPI variant, smaller and simpler than the SM4250 version; it focuses on audio/data interfaces across only 19 pins.
- Important symbols/configuration: `sm6115_lpi_pins`, `sm6115_groups`, `sm6115_functions`, and `sm6115_lpi_data` are the only real payload; functions are limited to `dmic*`, `i2s*`, `qua_mi2s*`, `swr_*`, `wsa_mclk`, plus GPIO.
- Dependencies/integration: same `pinctrl-lpass-lpi.h` and `lpi_pinctrl_probe`/`lpi_pinctrl_remove` integration pattern as SM4250; OF compatible is `qcom,sm6115-lpass-lpi-pinctrl`.
- Risks: many pins are dual-purpose between SoundWire and MI2S/I2S, so mux conflicts are inherent; unlike the TLMM drivers there is no wakeirq or tile metadata, so all behavior is in the pin/function/group tables.
- Study notes: this is a good minimal reference for the LPASS LPI model; compare it with SM4250 to separate generic LPI structure from SoC-specific audio routing differences.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6115.c`
- Purpose: SM6115 TLMM description split across three register “tiles” (`south`, `east`, `west`), with GPIOs, a special `UFS_RESET`, two SDC buses, and an MPM wakeirq map.
- Important symbols/configuration: `sm6115_tiles` and the tile enum feed the `tile` field in `PINGROUP` and `SDC_QDSD_PINGROUP`; `sm6115_groups` is dense and index-aligned; `sm6115_mpm_map` maps GPIOs to MPM wake interrupts; `sm6115_tlmm` sets `ngpios = 114`, which includes `UFS_RESET`.
- Dependencies/integration: depends on `pinctrl-msm.h` and the common Qualcomm probe path; board integration depends on both the OF compatible `qcom,sm6115-tlmm` and the tile-aware common code understanding the `tiles` metadata.
- Risks: tile selection is additional failure surface beyond register offsets; special pins use different base offsets (`0x78000`, `0x75000`, `0x73000`) and different tiles, so copy/paste errors can misaddress an entire non-GPIO block; function overlap is especially dense around camera, QUP, debug, and nav pins.
- Study notes: `ngpios` counting includes `UFS_RESET`; the standalone `*_groups[]` arrays show logical function reachability, but the `PINGROUP(id, TILE, ...)` rows are what actually bind those functions to mux slot order and register space.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6125.c`
- Purpose: SM6125 TLMM description for a larger mixed-use SoC, also tile-based (`south/east/west`) and much broader than SM6115 in audio, display, QUP, test, and RF/debug coverage.
- Important symbols/configuration: the payload is in `sm6125_pins`, the long `enum sm6125_functions`, the numerous `*_groups[]` arrays, the dense `sm6125_groups[]` table, and `sm6125_mpm_map`; `ngpios = 134` again implies `UFS_RESET` is treated as GPIO-capable.
- Dependencies/integration: same `pinctrl-msm.h` dependency model; notable metadata includes `tiles`, wakeirq map, and special pin groups for `UFS_RESET`, `SDC1_*`, and `SDC2_*`.
- Risks: this is one of the most error-prone files in the set because it mixes many narrowly named test/debug functions (`atest_usb*`, `atest_char*`, `qdss`, `qdss_cti`, `nav_pps`, `copy_gp`, `copy_phase`) with broad multiplexing overlap; duplicated group-name entries such as `qup14` on the same pin are intentional in data form but easy to misread as duplication bugs.
- Study notes: the SPDX header is dual-license, unlike most of the others; this file is a good example of Qualcomm’s “function family explosion” pattern where one logical hardware block gets many narrowly named mux selectors rather than a single umbrella function.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6350.c`
- Purpose: SM6350 TLMM description for a very large pin bank (`GPIO_0..GPIO_155`) plus `UFS_RESET` and two SDC buses; it is a high-density mux map with heavy debug, RF, camera, and audio coverage.
- Important symbols/configuration: `PINGROUP`, `SDC_PINGROUP`, and `UFS_RESET` are the core constructors; `sm6350_functions` includes both umbrella debug functions (`qdss_gpio`) and per-line selectors (`qdss_gpio0`..`qdss_gpio15`); `sm6350_pdc_map` is extensive; `sm6350_tlmm` sets `wakeirq_dual_edge_errata = true`, which is the standout SoC-specific quirk in this file.
- Dependencies/integration: uses the standard Qualcomm `pinctrl-msm.h` common layer and a direct `msm_pinctrl_probe()` call; integration is keyed by `qcom,sm6350-tlmm`.
- Risks: this file is especially sensitive to data-entry mistakes because many pins serve both generic and numbered QDSS roles, and some function arrays intentionally list repeated pins (`qup14`, `qup12`, `nav_pps`); the `wakeirq_dual_edge_errata` flag suggests interrupt behavior has SoC-specific caveats, so wakeirq changes should be treated carefully.
- Study notes: `ngpios = 157` includes the special `UFS_RESET`; this file is useful as a reference for richer Qualcomm pinctrl features: wakeirq errata flags, large PDC maps, per-debug-line mux functions, and broad coexistence of RF (`rffe*`), audio (`mi2s_*`, `btfm_slimbus`), camera, and QLINK muxes.
