## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imxrt1050-pinfunc.h`
- Purpose: DT binding header for i.MX RT1050 pin multiplexing. It enumerates legal pad/function selections as 5-cell tuples used by `fsl,pins`-style DTS pinctrl entries.
- Important symbols/configuration: `IMX_PAD_SION` is the software-input-on bit overlay. Every `MXRT1050_IOMUXC_*` macro expands to `<mux_reg conf_reg input_reg mux_mode input_val>`. Naming encodes pad first, then selected function, e.g. `GPIO_EMC_00_LPSPI2_SCK`.
- Dependencies: Standalone header guarded by `_DT_BINDINGS_PINCTRL_IMXRT1050_PINFUNC_H`; consumers are DTS/DTSI files and the i.MX pinctrl driver that interprets these cells.
- Integration role: Maps board-level pin assignments onto RT1050 IOMUXC registers for peripherals such as SEMC, FlexPWM, LPSPI, LPUART, ENET, USDHC, FlexIO, CSI, SAI, and GPIO banks.
- Risks and study notes: This is effectively register ABI data, so any wrong offset, mux mode, or daisy-chain `input_val` silently misroutes hardware. Many entries use `0x000` input registers, meaning no select-input programming is needed; others rely on exact daisy indices. The file appears table/generated in style, so edits should be cross-checked against the SoC reference manual rather than hand-derived.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imxrt1170-pinfunc.h`
- Purpose: DT binding header for i.MX RT1170 pad muxing, again exposing pin functions as tuple macros for use in device tree pinctrl nodes.
- Important symbols/configuration: `IMX_PAD_SION` has the same software-input-on meaning. Macros use the same 5-cell scheme, but RT1170 names reflect multiple pad domains: `GPIO_LPSR_*`, `GPIO_SNVS_*`, `WAKEUP_DIG`, `GPIO_EMC_B*`, `GPIO_AD_*`, `GPIO_SD_B*`, `GPIO_DISP_B*`. Some tuples use raw MMIO addresses such as `0x40C94000` rather than small offsets, reflecting distinct low-power/SNVS register blocks.
- Dependencies: Standalone include guarded by `_DT_BINDINGS_PINCTRL_IMXRT1170_PINFUNC_H`; consumed by DTS and interpreted by the NXP pinctrl binding machinery.
- Integration role: Central mux catalog for a much wider peripheral surface than RT1050, including low-power pads, SNVS/wakeup pads, SEMC, FlexSPI1/2, ENET 1G/QoS, video mux/LCDIF, LPSPI, LPI2C, LPUART, SAI, EMVSIM, FlexPWM, XBAR, and GPIO mux instances.
- Risks and study notes: Mixed address styles imply the consumer must understand per-domain register spaces; mistakes here would break suspend, wake, or secure-domain pads in non-obvious ways. Macro ordering is not always by function priority because some GPIO aliases appear first. Study this file as a declarative hardware map, not logic: the interesting details are mux mode numbers, nonzero select-input registers, and repeated peripherals appearing on multiple candidate pads.

## `sources/bpf-next/arch/arm/boot/dts/nxp/lpc/Makefile`
- Purpose: Lists LPC-family ARM DTBs to build.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_LPC18XX)` and `dtb-$(CONFIG_ARCH_LPC32XX)` gate board DTBs on Kconfig architecture selection.
- Dependencies: Uses the kernel DT build-system convention where `dtb-*` variables are collected by parent `Makefile`s.
- Integration role: Declares which NXP LPC board descriptions become binary `.dtb` artifacts in an ARM kernel build.
- Risks and study notes: This file is pure build manifest data. A missing board here prevents its DTB from being built even if the source exists; a wrong Kconfig selector builds nothing for the intended SoC family.

## `sources/bpf-next/arch/arm/boot/dts/nxp/ls/Makefile`
- Purpose: Build manifest for NXP Layerscape LS1021A DTBs and derived overlay-composed targets.
- Important symbols/configuration: `dtb-$(CONFIG_SOC_LS1021A)` enumerates base boards. The `*-dtbs += base.dtb overlay.dtbo` variables define composite outputs for HDMI/LVDS/RGB panel variants, followed by explicit `dtb-... += variant.dtb` lines to emit those final merged DTBs.
- Dependencies: Relies on the kernel DT overlay build rules recognizing `foo-dtbs` compound targets and `CONFIG_SOC_LS1021A`.
- Integration role: Encodes both plain-board builds and board-plus-display-overlay products for the TQMLS1021A/MBLS1021A platform family.
- Risks and study notes: Overlay target naming is part of the build contract; mismatches between `*-dtbs` variable names and emitted `dtb-*` names would break generated variant DTBs. This file is a good example of DT build-time composition, not just flat board listing.

## `sources/bpf-next/arch/arm/boot/dts/nxp/mxs/Makefile`
- Purpose: Build manifest for i.MX23/i.MX28 MXS-family DTBs.
- Important symbols/configuration: Single `dtb-$(CONFIG_ARCH_MXS)` list covering many board variants across both SoC generations.
- Dependencies: Standard kernel DT `Makefile` inclusion and `CONFIG_ARCH_MXS`.
- Integration role: Enables the ARM build to produce DTBs for a wide set of MXS reference, module, and product boards.
- Risks and study notes: Since all boards hang off one config symbol, list hygiene matters; an entry typo surfaces only at build time or packaging time. The presence of both SoC generations here explains why common binding headers like `mxs-pinfunc.h` exist.

## `sources/bpf-next/arch/arm/boot/dts/nxp/mxs/imx23-pinfunc.h`
- Purpose: i.MX23 pinctrl binding constants used in DTS files to select mux functions for each pad.
- Important symbols/configuration: Includes `mxs-pinfunc.h` for shared electrical-setting constants. Each macro name follows `PAD__FUNCTION`; values are compact encoded integers like `0x0000`, `0x0001`, `0x0002`, `0x0003`, where the low nibble varies by alternate function/GPIO selection. The file covers NAND/GPMI, LCD, SSP, AUART, EMI, PWM, I2C, ETM/JTAG, SAIF, and GPIO mappings.
- Dependencies: Depends on `mxs-pinfunc.h`; consumed by DTS pinctrl nodes for i.MX23 boards.
- Integration role: Provides the symbolic mux selector namespace for MXS pinctrl bindings, complementing shared drive/voltage/pull settings from the common header.
- Risks and study notes: The encoding scheme is implicit rather than documented here; the pinctrl driver or binding docs must define how these integers are decoded. Because many macros differ only in the low nibble, manual edits are error-prone. Good study approach: read values as `pad-id + function slot`, not as arbitrary hex constants.

## `sources/bpf-next/arch/arm/boot/dts/nxp/mxs/imx28-pinfunc.h`
- Purpose: i.MX28 pinctrl binding constant table, analogous to the i.MX23 header but for the larger i.MX28 pad set.
- Important symbols/configuration: Includes `mxs-pinfunc.h`. Macro names are `MX28_PAD_<pad>__<function>`, with values using the same compact encoded scheme. The surface is broader: GPMI, LCD, SSP0-3, AUART0-4, PWM, SAIF, I2C, SPDIF, ENET0/1, EMI/DDR, CAN, ETM/JTAG, and GPIO banks.
- Dependencies: Shared electrical property constants come from `mxs-pinfunc.h`; DTS files use these symbols in board pinctrl declarations.
- Integration role: This is the SoC-specific mux map that board `.dts` files need to convert peripheral wiring into pinctrl data.
- Risks and study notes: The header mixes primary functions, alternates, and GPIO aliases densely, so collisions or copy/paste mistakes are easy. Some names reflect hardware signal renaming between mux domains, e.g. SSP/SAIF/ENET event reuse; that matters when tracing why a board chose a non-obvious pad. Treat it as generated binding data.

## `sources/bpf-next/arch/arm/boot/dts/nxp/mxs/mxs-pinfunc.h`
- Purpose: Shared MXS pinctrl electrical-property constants.
- Important symbols/configuration: Defines `MXS_DRIVE_*`, `MXS_VOLTAGE_*`, and `MXS_PULL_*` enumerations for DT properties `fsl,drive-strength`, `fsl,voltage`, and `fsl,pull-up`.
- Dependencies: Included by `imx23-pinfunc.h` and `imx28-pinfunc.h`; consumed transitively by DTS pinctrl nodes.
- Integration role: Separates common electrical settings from SoC-specific mux tables, keeping the per-SoC headers focused on mux selectors.
- Risks and study notes: These numeric values are binding ABI. Changing them would reinterpret existing DTS files. There is no validation logic here; correctness depends on matching the driver’s expected encoding.

## `sources/bpf-next/arch/arm/boot/dts/nxp/vf/Makefile`
- Purpose: Build manifest for Vybrid VF500/VF610 DTBs.
- Important symbols/configuration: `dtb-$(CONFIG_SOC_VF610)` includes both Cortex-A and Cortex-M4-oriented board DTBs like `vf610m4-*`.
- Dependencies: Standard DT build rules and `CONFIG_SOC_VF610`.
- Integration role: Declares which Vybrid board descriptions are compiled into deployable DTBs.
- Risks and study notes: Mixed A-core and M4-oriented DTBs under one selector suggest shared source tree coverage for heterogenous-core products; missing entries here would hide valid DTS sources from builds.

## `sources/bpf-next/arch/arm/boot/dts/nxp/vf/vf610-pinfunc.h`
- Purpose: Vybrid VF610 pad mux binding header for DTS pinctrl nodes.
- Important symbols/configuration: Defines alternate function constants `ALT0`..`ALT7`, then macros expanding to 4-cell tuples `<mux_reg input_reg mux_mode input_val>`. Names are `VF610_PAD_<pad>__<function>`. The file covers GPIO, RMII/ENET, DCU/LCD, MLB, trace/JTAG, SAI/ESAI, UART, I2C, DSPI/QSPI, ESDHC, VIU, DDR pads, and boot/source-control signals.
- Dependencies: Standalone guarded include; used by DTS files targeting VF610 and interpreted by the VF610 pinctrl binding/driver.
- Integration role: Converts board wiring into stable symbolic mux selections. The dedicated `ALT*` macros improve readability versus raw mode numbers.
- Risks and study notes: Input select registers are optional per tuple, so `0x000` can mean “no daisy” rather than “invalid.” Some entries expose the same functional signal on multiple pads with distinct `input_val`s; tracing UART/I2C conflicts requires paying attention to both mux mode and input select. DDR pad macros at the end are fixed-function and document register coverage rather than real mux choices.

## `sources/bpf-next/arch/arm/boot/dts/qcom/Makefile`
- Purpose: Build manifest for ARM Qualcomm board DTBs.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_QCOM)` holds a long flat list spanning APQ, MSM, IPQ, MDM, and SDX product lines.
- Dependencies: Standard kernel DT build collection and `CONFIG_ARCH_QCOM`.
- Integration role: Makes the selected Qualcomm platform DT sources visible to the ARM build.
- Risks and study notes: The file is intentionally flat, so SoC-family grouping exists only by filename prefixes. Maintenance risk is naming consistency; no per-SoC config split means one architecture symbol controls a large fleet.

## `sources/bpf-next/arch/arm/boot/dts/realtek/Makefile`
- Purpose: Build manifest for ARM Realtek DTBs in this subtree.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_REALTEK)` emits two `rtd1195-*` board DTBs.
- Dependencies: Standard DT build rules and `CONFIG_ARCH_REALTEK`.
- Integration role: Minimal board enumeration layer for Realtek ARM devices.
- Risks and study notes: Small manifest, low complexity. The main failure mode is forgetting to add new board DTBs here.

## `sources/bpf-next/arch/arm/boot/dts/renesas/Makefile`
- Purpose: Build manifest for Renesas ARM DTBs across multiple SoC families.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_RENESAS)` contains a broad mixed list covering RZ/A, RZ/G, SH-Mobile, and R-Car boards.
- Dependencies: Standard DT build system and `CONFIG_ARCH_RENESAS`.
- Integration role: Aggregates many Renesas board targets under one architecture selector.
- Risks and study notes: Flat enumeration means the filename is the primary taxonomy. This is build metadata only, but it implicitly defines release coverage for the Renesas ARM portfolio.

## `sources/bpf-next/arch/arm/boot/dts/rockchip/Makefile`
- Purpose: Build manifest for Rockchip ARM DTBs.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_ROCKCHIP)` lists RV11xx, RK30xx, RK31xx, RK32xx, and RK3288-family boards.
- Dependencies: Standard kernel DT build machinery and `CONFIG_ARCH_ROCKCHIP`.
- Integration role: Declares which Rockchip board DTS files are compiled for ARM.
- Risks and study notes: Large board surface under one config symbol. The repeated RK3288 variants make naming discipline important, especially for downstream packaging that may key off filename patterns.

## `sources/bpf-next/arch/arm/boot/dts/samsung/Makefile`
- Purpose: Build manifest for Samsung ARM DTBs, organized by SoC family Kconfig symbols.
- Important symbols/configuration: Separate `dtb-$(CONFIG_ARCH_EXYNOS3)`, `...EXYNOS4`, `...EXYNOS5`, `...S3C64XX`, and `...S5PV210` lists.
- Dependencies: Standard DT build rules and the corresponding Samsung architecture config options.
- Integration role: Family-level split lets the build include only relevant board sets for the selected Samsung architecture.
- Risks and study notes: Compared with flatter manifests, this one better mirrors hardware families. The main maintenance risk is placing a board under the wrong family symbol, which would hide it for the correct kernel configuration.

## `sources/bpf-next/arch/arm/boot/dts/samsung/exynos-pinctrl.h`
- Purpose: Shared DT binding constants for Samsung Exynos pinctrl configuration.
- Important symbols/configuration: Defines pull states, power-down behavior (`EXYNOS_PIN_PDN_*`), and family-specific drive-strength encodings for Exynos4, Exynos5260, and Exynos5420-era blocks. Also defines function numbers `EXYNOS_PIN_FUNC_INPUT/OUTPUT/2...6/EINT`.
- Dependencies: Standalone header for Samsung Exynos DTS files and Exynos pinctrl binding consumers.
- Integration role: Supplies the symbolic values used in pinctrl nodes so DTS authors avoid raw numeric encodings for pull, drive, and mux selection.
- Risks and study notes: Drive-strength values are not uniform across Exynos families; that is the key detail here. Reusing the wrong family macro set would misprogram pads despite apparently valid DTS syntax.

## `sources/bpf-next/arch/arm/boot/dts/samsung/s3c64xx-pinctrl.h`
- Purpose: DT binding constants for Samsung S3C64xx pinctrl.
- Important symbols/configuration: Defines pull settings and function numbers `INPUT`, `OUTPUT`, `2`..`6`, `EINT`.
- Dependencies: Standalone header for S3C64xx DTS sources.
- Integration role: Provides the numeric ABI for S3C64xx pin configuration properties in device tree.
- Risks and study notes: Simpler than Exynos and S5PV210 because it lacks power-down and drive-strength enums. The external-interrupt function is `7`, not `0xf`, so it should not be mixed mentally with later Samsung families.

## `sources/bpf-next/arch/arm/boot/dts/samsung/s5pv210-pinctrl.h`
- Purpose: DT binding constants for Samsung S5PV210 pinctrl.
- Important symbols/configuration: Defines pull states, power-down states, drive-strength levels, and mux function numbers. `S5PV210_PIN_FUNC_EINT` is `0xf`, with `S5PV210_PIN_FUNC_F` as an alias.
- Dependencies: Standalone header consumed by S5PV210 DTS files.
- Integration role: Common symbolic layer for S5PV210 board pinctrl nodes.
- Risks and study notes: This header looks close to the Exynos one, but it is a separate ABI surface. The drive-level encoding also uses the non-monotonic `LV2=2`, `LV3=1` pattern, which is easy to misremember.

## `sources/bpf-next/arch/arm/boot/dts/sigmastar/Makefile`
- Purpose: Build manifest for SigmaStar/MStar ARM DTBs.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_MSTARV7)` lists several Infinity-family and Mercury5 boards.
- Dependencies: Standard DT build rules and `CONFIG_ARCH_MSTARV7`.
- Integration role: Enumerates deployable DTBs for this ARM SoC family.
- Risks and study notes: Pure manifest data; the main value is mapping supported board names to a single architecture switch.

## `sources/bpf-next/arch/arm/boot/dts/socionext/Makefile`
- Purpose: Build manifest for Socionext Milbeaut and UniPhier ARM DTBs.
- Important symbols/configuration: Splits outputs between `CONFIG_ARCH_MILBEAUT` and `CONFIG_ARCH_UNIPHIER`; UniPhier uses a multi-line board list while Milbeaut currently emits one DTB.
- Dependencies: Standard DT build-system variable collection.
- Integration role: Connects family-level Kconfig selection to the set of board DTB outputs.
- Risks and study notes: The family split is straightforward. Because UniPhier and Milbeaut coexist in one directory subtree, the config split is what prevents cross-family overbuilds.
