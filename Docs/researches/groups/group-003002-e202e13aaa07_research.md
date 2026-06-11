## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6765.c`
Purpose: data-only MediaTek MT6765 pinctrl driver binding SoC-specific pin register layouts into the generic `pinctrl-paris` backend.

Important symbols/configuration: `PIN_FIELD_BASE`/`PINS_FIELD_BASE` encode per-pin/per-range register mappings across 8 IO config bases; `mt6765_*_range[]` tables define mode, direction, input/output, Schmitt trigger, pull up/down, TDSEL/RDSEL, drive strength, advanced pull (`PUPD`, `R0`, `R1`), and input enable. `mt6765_reg_cals` indexes those tables by `PINCTRL_PIN_REG_*`. `mt6765_eint_hw` sets EINT limits (`ap_num = 160`, `db_cnt = 13`, `db_time = debounce_time_mt6765`). `mt6765_data` wires in combo bias helpers, raw drive helpers, and advanced pull helpers.

Dependencies: `pinctrl-mtk-mt6765.h` supplies `mtk_pins_mt6765` and debounce data; `pinctrl-paris.h` supplies the generic MediaTek pinctrl core, register calc macros, and probe/helper callbacks.

Integration role: matched by `compatible = "mediatek,mt6765-pinctrl"` and registered through `mtk_paris_pinctrl_probe`; this file is the SoC descriptor layer between DT and the common driver.

Risks: almost all behavior is table-driven, so bad offsets/bit positions would misconfigure pins with no local guardrails. Many feature tables only cover subsets of pins even though mode/dir cover `0..202`, so unsupported-feature assumptions must be checked against the header/common code.

Study notes: read this alongside `pinctrl-mtk-mt6765.h` for pin numbering/groups and `pinctrl-paris.h` for how `PINCTRL_PIN_REG_*` tables are consumed.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6779.c`
Purpose: MT6779-specific pinctrl register map for the common MediaTek Paris pinctrl implementation.

Important symbols/configuration: mode/dir/DI/DO are described in regular 32-pin register chunks; feature tables cover IES, SMT, pull-up, pull-down, drive strength, and advanced pull state (`PUPD`, `R0`, `R1`). `mt6779_pinctrl_register_base_names[]` names 8 register blocks (`gpio`, `iocfg_rm`, `iocfg_br`, `iocfg_lm`, `iocfg_lb`, `iocfg_rt`, `iocfg_lt`, `iocfg_tl`). `mt6779_eint_hw` exposes `ap_num = 195` and uses `debounce_time_mt2701`. `mt6779_data` enables `ies_present`, combo bias helpers, raw drive helpers, and advanced pull helpers.

Dependencies: `pinctrl-mtk-mt6779.h` for pin descriptors/debounce table, `pinctrl-paris.h` for generic register decoding and probe path.

Integration role: SoC descriptor matched by `mediatek,mt6779-pinctrl`, then handed to `mtk_paris_pinctrl_probe` via `.data` in OF match.

Risks: the pin feature model is uneven; some pins participate in PU/PD/PUPD/R0/R1 and others do not, so board code must rely on actual supported controls. The debounce table reuse from `mt2701` is intentional in code but worth validating against hardware docs when studying behavior.

Study notes: compare with MT6765 to see the same Paris pattern with different base naming and fewer exposed controls (`TDSEL`/`RDSEL` are not present here).

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6795.c`
Purpose: MT6795 pinctrl description for the Paris backend, with older-style pull configuration and more explicit per-subsystem pad handling.

Important symbols/configuration: `PIN_FIELD15`/`PIN_FIELD16`/`PINS_FIELD16` change the register packing assumptions from newer 32-bit-per-bank layouts. Tables cover classic `PULLEN`/`PULLSEL` plus `PUPD`, `R0`, `R1`, drive strength, slew rate (`SR`), IES/SMT, DI/DO, mode, and direction. `mt6795_pull_type[]` assigns each pin either `MTK_PULL_PULLSEL_TYPE` or `MTK_PULL_PUPD_R1R0_TYPE`, which is central to bias handling. `mt6795_data` uses rev1 bias/drive helpers and advertises `nfuncs = 8`. `mt6795_eint_hw` sets `ports = 7`, `ap_num = 224`, `db_cnt = 32`.

Dependencies: `pinctrl-mtk-mt6795.h` for pin data, `pinctrl-paris.h` for framework logic and PM ops.

Integration role: this file is the SoC policy/configuration layer consumed by `mtk_paris_pinctrl_probe`; the platform driver also hooks sleep PM via `mtk_paris_pinctrl_pm_ops`.

Risks: the mixed pull model is easy to misuse; correctness depends on `pull_type[]` matching the per-pin register tables. Several comments group pins by function block (KROW, DPI, MSDC0-3), which helps auditing but also shows that many pads use bespoke control registers.

Study notes: this file is a good reference for older MediaTek SoCs where pull control is not uniformly `PU/PD`-based and where rev1 helper paths matter.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6797.c`
Purpose: minimal MT6797 pinctrl registration file that only describes GPIO mode, direction, input, and output state.

Important symbols/configuration: `mt6797_pin_mode_range`, `mt6797_pin_dir_range`, `mt6797_pin_di_range`, and `mt6797_pin_do_range` each cover pins `0..261`. `mt6797_pinctrl_register_base_names[]` declares 5 bases (`gpio`, `iocfgl`, `iocfgb`, `iocfgr`, `iocfgt`). `mt6797_data` contains only the basic register calc tables, pin array, group count, and base names.

Dependencies: `pinctrl-mtk-mt6797.h` for `mtk_pins_mt6797`; `pinctrl-paris.h` for `PIN_FIELD`, `MTK_RANGE`, and the generic probe function.

Integration role: OF match `mediatek,mt6797-pinctrl` routes to the common Paris probe, but this SoC descriptor exposes far fewer configuration capabilities than the other MediaTek files shown.

Risks: no IES/SMT/pull/drive tables are registered here, so either those controls are unavailable, handled elsewhere, or intentionally unsupported in this subset. Consumers expecting richer pinconf operations would need to verify common-code fallbacks.

Study notes: this is the cleanest example of the Paris SoC wrapper when only basic GPIO mux/state programming is needed.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6878.c`
Purpose: large MT6878 pinctrl data file mapping a modern MediaTek SoC with multiple IO config regions, advanced drive settings, resistor selection, and mixed pull-control styles.

Important symbols/configuration: 10 base names (`gpio`, `iocfg_bl`, `iocfg_bm`, `iocfg_br`, `iocfg_bl1`, `iocfg_br1`, `iocfg_lm`, `iocfg_lt`, `iocfg_rm`, `iocfg_rt`). Tables cover mode/dir/DI/DO, IES/SMT, PU/PD, `PUPD`+`R0`+`R1`, standard drive strength, advanced drive strength (`DRV_ADV`), and resistor selection (`RSEL`). `mt6878_pull_type[]` classifies pins into `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PU_PD_RSEL_TYPE`, or `MTK_PULL_PUPD_R1R0_TYPE`. `mt6878_data` enables `nfuncs = 8`, explicit `eint_pins_mt6878`, combo bias helpers, and advanced drive helpers.

Dependencies: `pinctrl-mtk-mt6878.h` for pins/EINT data/debounce table, `pinctrl-paris.h` for core logic and PM ops.

Integration role: matched as `mediatek,mt6878-pinctrl`; this is the hardware-description layer that tells the generic Paris driver how to program every exposed pin capability.

Risks: the control model is heterogeneous and dense; correctness depends on `pull_type[]`, `DRV_ADV`, and `RSEL` tables staying in sync. The register calc table maps `PINCTRL_PIN_REG_SR` to `mt6878_pin_dir_range`, which is unusual and worth verifying during deeper study because it does not expose a dedicated slew-rate table here.

Study notes: study this alongside the common bias/adv-drive helper code first; otherwise the distinction between `PU/PD`, `PUPD/R0/R1`, and `RSEL` pins is hard to reason about from tables alone.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6893.c`
Purpose: MT6893 pinctrl descriptor for the Paris backend, covering mixed pull models, advanced drive strength, and resistor selection.

Important symbols/configuration: 10 base names (`base`, `rm`, `bm`, `bl`, `br`, `lm`, `lb`, `rt`, `lt`, `tl`). Tables define SMT, IES, PU, PD, normal drive, advanced drive (`DRV_ADV`), `PUPD`, `R0`, `R1`, and `RSEL`, in addition to basic mode/dir/DI/DO. `mt6893_pull_type[]` is central: it tags each pin as `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PUPD_R1R0_TYPE`, or `MTK_PULL_PU_PD_RSEL_TYPE`. `mt6893_data` uses combo bias helpers, rev1 drive helpers, raw advanced-drive helpers, and `nfuncs = 8`. `mt6893_eint_hw` exposes `ap_num = 224`.

Dependencies: `pinctrl-mtk-mt6893.h` for pin definitions, `pinctrl-paris.h` for core support and suspend/resume ops.

Integration role: standard MediaTek SoC registration via OF match `mediatek,mt6893-pinctrl` and `mtk_paris_pinctrl_probe`.

Risks: like MT6878, this file mixes several bias-control schemes on one SoC; any mismatch between `pull_type[]` and the per-register tables would produce wrong electrical behavior. `PINCTRL_PIN_REG_SR` is again mapped to `mt6893_pin_dir_range`, which is notable because no dedicated slew-rate table is present.

Study notes: compare with MT6878 to see a similar “modern SoC” shape but different base naming, different EINT debounce source, and more use of raw advanced-drive helpers.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7620.c`
Purpose: MT7620/RT2880-family MIPS pinmux driver using the `pinctrl-mtmips` framework rather than the MediaTek Paris backend.

Important symbols/configuration: a set of `MT7620_GPIO_MODE_*` bit positions and enum values define mux selector fields for UART0/UARTF, NAND/SD, PCIe, watchdog, MDIO, and other shared functions. `mtmips_pmx_func` arrays enumerate alternate functions per group; `mt7620a_pinmux_data[]` assembles them via `GRP`/`GRP_G`. Notable multi-mode groups are `uartf`, `wdt`, `pcie`, and `nd_sd`.

Dependencies: `pinctrl-mtmips.h` provides `FUNC`, `GRP`, `GRP_G`, `mtmips_pinctrl_init`, and the MTMIPS data structures; standard platform/OF/module headers provide driver plumbing.

Integration role: `mt7620_pinctrl_probe()` just passes the group table to `mtmips_pinctrl_init()`. OF matches both `"ralink,mt7620-pinctrl"` and legacy `"ralink,rt2880-pinmux"`.

Risks: several groups multiplex unrelated peripherals through the same mode field, so DT selections are inherently mutually exclusive. The symbolic constants must stay aligned with SoC register documentation because the driver is little more than declarative mux metadata.

Study notes: unlike the MediaTek smartphone SoCs above, this code describes top-level mux choices only; there are no per-pin bias/drive tables in this file.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7621.c`
Purpose: MT7621 pinmux description for the MTMIPS pinctrl subsystem.

Important symbols/configuration: defines mode bits for UART1, I2C, UART2/3 shared modes, JTAG, watchdog, PCIe reset/refclk, MDIO, RGMII, SPI, and SDHCI. Function arrays describe alternate uses such as `uart3/i2s/spdif3`, `uart2/pcm/spdif2`, `spi/nand1`, and `sdhci/nand2`. `mt7621_pinmux_data[]` uses `GRP_G` where a GPIO fallback or multi-value selector exists.

Dependencies: `pinctrl-mtmips.h` for mux data structures/macros and initialization, plus standard Linux platform/OF/module headers.

Integration role: OF-matched platform driver (`"ralink,mt7621-pinctrl"` and `"ralink,rt2880-pinmux"`) whose probe delegates to `mtmips_pinctrl_init()` with the local mux table.

Risks: shared groups mean feature conflicts are resolved purely by mode selection; choosing one function disables the others on the same pins. The driver is table-driven and does not validate board-level exclusivity beyond what the mode bits encode.

Study notes: compare with MT7620 to understand the MTMIPS pattern: define selector constants, list per-group alternates, then hand a static group table to the common MTMIPS init path.
