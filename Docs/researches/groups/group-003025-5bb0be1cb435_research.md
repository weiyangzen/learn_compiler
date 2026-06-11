## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-apq8064.c`
- Purpose: SoC-specific Qualcomm APQ8064 pinctrl driver. It describes 90 GPIO pins plus 6 dedicated SDC pins, all muxable functions, register layout, and the DT-facing platform driver.
- Important symbols/configuration: `apq8064_pins`, `apq8064_functions`, `apq8064_groups`, `apq8064_pinctrl`; `PINGROUP()` encodes GPIO register spacing at `0x1000 + 0x10 * id` and interrupt routing via `intr_target_reg = 0x400 + 0x4 * id`; `SDC_PINGROUP()` models fixed-function SDC pads with only pull/drive control. `NUM_GPIO_PINGROUPS` is `90`.
- Dependencies: Linux module / OF / platform-driver glue plus `pinctrl-msm.h`, which supplies `msm_pinctrl_probe()` and the Qualcomm pinctrl helper macros/structs (`PINCTRL_PINGROUP`, `APQ_PIN_FUNCTION`, `struct msm_pingroup`, `struct msm_pinctrl_soc_data`).
- Integration role: Registers `qcom,apq8064-pinctrl` at `arch_initcall` time and hands the static SoC description to the shared MSM pinctrl core in `apq8064_pinctrl_probe()`.
- Risks: `cam_mclk_groups` is written as `"gpio4" "gpio5"` with no comma, so C concatenates it into a single `"gpio4gpio5"` string; that is a visible table bug. The rest of the file is heavily table-driven, so pin/function mismatches are easy to introduce and hard to detect without board testing.
- Study notes: Read it in this order: function enum `APQ_MUX_*` -> `*_groups[]` string lists -> `apq8064_functions[]` -> `apq8064_groups[]`. APQ8064 exposes many overlapping GSBI, audio, HDMI, WLAN, and SDC mux options on a small GPIO bank, so conflicts are encoded almost entirely in the `PINGROUP(...)` rows.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-apq8084.c`
- Purpose: Qualcomm APQ8084 pinctrl driver covering 147 GPIOs plus 6 SDC pins, with a much larger BLSP-centric mux matrix than APQ8064.
- Important symbols/configuration: `PINGROUP()` defines 8 function slots per GPIO and uses `ctl/io/intr_*` registers at `0x1000 + 0x10 * id`; interrupt programming differs from APQ8064 (`intr_ack_high = 0`, `intr_target_bit = 5`, `intr_detection_width = 2`). `SDC_PINGROUP()` uses fixed control registers `0x2044` and `0x2048`. `NUM_GPIO_PINGROUPS` is `147`.
- Dependencies: Same Linux platform/OF/module scaffolding and `pinctrl-msm.h` shared Qualcomm helpers.
- Integration role: Binds to `qcom,apq8084-pinctrl` and forwards the static `apq8084_pinctrl` description to `msm_pinctrl_probe()`.
- Risks: The mux matrix is dense and overlapping: BLSP SPI/UART/UIM/I2C, PCIe, HDMI, TSIF, MI2S, SDC, and debug signals all reuse the same pads. This file is pure declarative data, so incorrect entries will compile cleanly but cause runtime mux conflicts. Several function group lists contain many alternates for the same pins, which increases maintenance risk.
- Study notes: APQ8084 is best studied by subsystem: BLSP first, then camera/CCI, then audio, display, storage, and PCIe. The `*_groups[]` arrays show the public function-to-group mapping; `apq8084_groups[]` shows the authoritative per-pin alternate-function order.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-eliza.c`
- Purpose: Newer Qualcomm TLMM driver for Eliza. It models 185 GPIO-numbered pads plus a dedicated `UFS_RESET` pad, supports egpio mode, wake IRQ mapping, and a large modern mux set.
- Important symbols/configuration: `REG_SIZE` is `0x1000`. `PINGROUP()` provides 12 function slots including `msm_mux_gpio` and `msm_mux_egpio`, plus wakeup-related interrupt bits (`intr_wakeup_present_bit = 6`, `intr_wakeup_enable_bit = 7`). Special pad helpers are `SDC_QDSD_PINGROUP()` and `UFS_RESET()`. `eliza_pdc_map[]` maps GPIOs to PDC wake IRQs. `eliza_tlmm.egpio_func = 11`.
- Dependencies: Linux module / OF / platform code plus `pinctrl-msm.h` shared TLMM definitions and `msm_pinctrl_probe()`.
- Integration role: Binds to `qcom,eliza-tlmm`; `eliza_tlmm` is the complete SoC description passed to the common TLMM driver.
- Risks: The file explicitly keeps dummy groups to preserve pin index alignment; that means the pin namespace is dense but not every numbered pin is requestable. Many function group arrays include repeated entries or multiple alternative locations, which may be intentional but makes data review error-prone. Wake IRQ correctness depends entirely on `eliza_pdc_map[]`.
- Study notes: The key Eliza-specific features are `egpio`, dummy pin groups, and wake IRQ mapping. For review, compare `gpio_groups[]` against the indexed `eliza_groups[]` comment: some pin numbers exist only as placeholders, while real routing is defined in the indexed `PINGROUP(...)` table.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-glymur.c`
- Purpose: Qualcomm TLMM driver for Glymur, with a variant table for `mahua`. It covers a very large GPIO space, egpio support, wake IRQ mapping, and special UFS/SDC handling.
- Important symbols/configuration: `glymur_functions[]`, `glymur_groups[]`, `glymur_pdc_map[]`, `mahua_pdc_map[]`; `PINGROUP()` again provides 12 mux slots including egpio mode, while `UFS_RESET()` and `SDC_QDSD_PINGROUP()` model nonstandard pads. Two `msm_pinctrl_soc_data` instances share the same pins/functions/groups but differ in wakeirq map.
- Dependencies: Standard Linux driver headers, `of_device_get_match_data()` from `<linux/of_device.h>`, `<linux/pinctrl/pinctrl.h>`, and the shared Qualcomm TLMM helpers in `pinctrl-msm.h`.
- Integration role: `glymur_tlmm_probe()` selects SoC data from DT match `.data`, so one driver binary serves both `qcom,glymur-tlmm` and `qcom,mahua-tlmm`.
- Risks: Visible descriptor mismatch: `glymur_pins[]` only defines pins `0..249`, but `glymur_groups[]` also references pin numbers `250..253` for `ufs_reset` and `sdc2_*`. That means the group tables reference pins not present in `npins`, which is a strong correctness risk in the static data. The two wakeirq maps are nearly identical, so maintaining divergence between `glymur_pdc_map` and `mahua_pdc_map` is also easy to get wrong.
- Study notes: This file is essentially a superset TLMM description with variant wakeup routing. Review it in layers: shared pin/function/group data first, then the variant-specific `of_match` table and wakeirq maps. The interesting hardware domains are QUP buses, QDSS GPIO export, USB sideband pads, PCIe clocks, and egpio-only ranges.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-hawi.c`
- Purpose: Qualcomm Hawi TLMM driver with GPIOs, egpio-capable pads, `UFS_RESET`, dedicated `SDC2_*` pads, and a PDC wake IRQ map.
- Important symbols/configuration: `PINGROUP()` has 12 mux slots including egpio; `SDC_QDSD_PINGROUP()` and `UFS_RESET()` model special pads; `hawi_pdc_map[]` carries wake-routing data; `hawi_tlmm.egpio_func = 11`; `ngpios = 227` means GPIO-capable space includes `UFS_RESET` but excludes the three SDC2 pads.
- Dependencies: Linux module/OF/platform scaffolding and `pinctrl-msm.h`.
- Integration role: Binds to `qcom,hawi-tlmm` and delegates all operational behavior to the common MSM TLMM core via `msm_pinctrl_probe()`.
- Risks: Like Eliza, the file uses dummy groups to preserve index alignment, so not every numbered slot is a normal requestable GPIO. The muxing is especially dense around QUP, display sync, nav/GNSS, UIM, QSPI/SDC4, and egpio ranges; small data-entry mistakes can silently remap board-critical pins. Wake behavior depends on the large static `hawi_pdc_map[]`.
- Study notes: Hawi mixes consumer I/O (`i2s*`, `uim*`, `usb*`) with modem/nav/debug functions on the same pads. Track conflicts from `*_groups[]` into the indexed `hawi_groups[]` table; that table is the best single view of each pin’s alternate-function priority.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq4019.c`
- Purpose: QCA/Qualcomm IPQ4019 pinctrl driver for a networking SoC. It describes 100 GPIOs and a mux matrix centered on Ethernet, Wi-Fi, QPIC, BLSP, LEDs, and audio.
- Important symbols/configuration: `qca_mux_*` enum and `QCA_PIN_FUNCTION(...)` macros are QCA-specific rather than MSM/APQ-style. `PINGROUP()` exposes 15 function slots and additionally sets `.od_bit = 12`, indicating explicit open-drain support in the register layout. `ipq4019_pinctrl.pull_no_keeper = true` is a visible hardware capability flag.
- Dependencies: Linux driver scaffolding and `pinctrl-msm.h`, reused here for QCA TLMM-style data structures and probing.
- Integration role: Registers `qcom,ipq4019-pinctrl`; `ipq4019_pinctrl_probe()` passes the SoC descriptor to the shared probe routine.
- Risks: The pin map is highly multiplexed between networking and peripheral roles: RMII/RGMII/SDIO/QPIC/Wi-Fi/LED/audio often share the same pins. Large stretches of `ipq4019_groups[]` are `NA`, so manual auditing must distinguish truly unused pads from omitted features. Since this is all static table data, mistakes are likely runtime-only failures.
- Study notes: IPQ4019 is easier to read by function family than by pin number. Start with `rgmii`, `rmii`, `wifi0`, `wifi1`, `qpic`, and `sdio`, then check the matching `PINGROUP(...)` rows for shared pads such as GPIOs `52..63`, where storage, test mode, LEDs, and audio all collide.
