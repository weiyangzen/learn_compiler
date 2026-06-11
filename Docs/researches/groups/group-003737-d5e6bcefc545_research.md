## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2044.h`
Purpose: SG2044 pinctrl DT ABI header. Important symbols: `PINMUX(pin, mux)` packs a 16-bit pin ID plus 8-bit mux into one cell, and `PIN_*` enumerates a large SoC-wide pin namespace across SMBus, PCIe, SPI flash, eMMC/SDIO, RGMII, UART/SPI/JTAG/GPIO, boot/mode straps, clocks, reset, and test pins. Dependencies: none. Integration: DTS pin groups reference these IDs for the SG2044 pinctrl driver. Risks/study: values are ABI and the flat numbering must stay stable; special-purpose strap/test pins are mixed with normal I/O, so review consumers carefully.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-starfive-jh7100.h`
Purpose: JH7100 pinctrl binding constants for pad numbering and a packed GPIO-mux encoding. Important symbols: `PAD_GPIO*`, `PAD_FUNC_SHARE*`, `GPIOMUX(n, dout, doen, din)`, `GPO_REVERSE`, extensive `GPO_*` output selectors, `GPI_*` input selectors, and `GPI_NONE`. Dependencies: none. Integration: DTS uses the packed mux word to describe GPIO number, output/input signal routing, and inversion bits consumed by the StarFive pinctrl driver. Risks/study: this is not a simple enum header; the packed bit layout is the key ABI, and reverse-bit use via `0x80000000` deserves attention when debugging signal polarity.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra-io-pad.h`
Purpose: Tegra I/O pad source-voltage selector constants. Important symbols: `TEGRA_IO_PAD_VOLTAGE_1V8` and `TEGRA_IO_PAD_VOLTAGE_3V3`. Dependencies: none. Integration: DTS pad configuration nodes use these values for Tegra pad-voltage properties. Risks/study: tiny header but ABI-sensitive; only two legal source-rail levels are exposed here.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra-xusb.h`
Purpose: Tegra XUSB pad-controller lane-type constants. Important symbols: `TEGRA_XUSB_PADCTL_PCIE` and `TEGRA_XUSB_PADCTL_SATA`. Dependencies: none. Integration: DTS uses these IDs when configuring multiplexed XUSB/PCIe/SATA lanes. Risks/study: values are intentionally minimal and likely map directly to padctl hardware mode selection.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra.h`
Purpose: Common Tegra pinctrl property values. Important symbols: enable/disable flags, pull selectors, low-power drive divisors, and slew-rate enums. Dependencies: none. Integration: shared by Tegra DTS files for properties such as `nvidia,enable-input`, `nvidia,tristate`, pull mode, drive mode, and slew settings. Risks/study: comments define exactly which DT properties consume `TEGRA_PIN_ENABLE/DISABLE`; do not reuse these values outside the documented property set without checking driver semantics.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-zynq.h`
Purpose: Zynq MIO I/O-standard constants. Important symbols: `IO_STANDARD_LVCMOS18/25/33` and `IO_STANDARD_HSTL`. Dependencies: none. Integration: DTS pin configuration nodes use these to select supply/interface standards. Risks/study: numeric choices are opaque ABI values rather than electrical voltages alone, so driver/docs must stay aligned.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-zynqmp.h`
Purpose: ZynqMP pinctrl constants for I/O voltage level and slew rate. Important symbols: `IO_STANDARD_LVCMOS33`, `IO_STANDARD_LVCMOS18`, `SLEW_RATE_FAST`, and `SLEW_RATE_SLOW`. Dependencies: none. Integration: DTS pin nodes use these values for per-MIO electrical setup. Risks/study: unlike plain Zynq, voltage selection here is a bit-valued choice, so avoid assuming cross-header compatibility.

## `sources/bpf-next/include/dt-bindings/pinctrl/qcom,pmic-gpio.h`
Purpose: Qualcomm PMIC GPIO binding constants covering pull-up type, drive strength, per-PMIC power-source selections, and string-valued function names. Important symbols: `PMIC_GPIO_PULL_*`, `PMIC_GPIO_STRENGTH_*`, multiple `PMxxxx_GPIO_*` supply selectors, `PMIC_GPIO_FUNC_*`, and model-specific aliases like `PM8038_GPIO1_2_LPG_DRV`. Dependencies: none. Integration: DTS for Qualcomm PMIC GPIO controllers uses these numeric/string literals in binding properties. Risks/study: model-specific supply enums are not interchangeable, notes document pins with reduced option sets, and function aliases intentionally collapse to common strings.

## `sources/bpf-next/include/dt-bindings/pinctrl/qcom,pmic-mpp.h`
Purpose: Qualcomm PMIC MPP binding constants for power-source levels, analog mux routes, analog-output levels, and function strings. Important symbols: per-PMIC `PMxxxx_MPP_*` level enums, `PMIC_MPP_AMUX_ROUTE_*`, `PMIC_MPP_AOUT_LVL_*`, and `PMIC_MPP_FUNC_*`. Dependencies: none. Integration: DTS uses these values to configure MPP pins across multiple PMIC generations. Risks/study: per-chip level encodings differ materially, so reuse only within the correct PMIC family; analog-route constants are part of the DT ABI too.

## `sources/bpf-next/include/dt-bindings/pinctrl/r7s72100-pinctrl.h`
Purpose: Renesas RZ/A1 pinmux packing helper. Important symbols: `RZA1_PINS_PER_PORT` and `RZA1_PINMUX(b, p, f)` which stores port/pin in low bits and alternate function in upper 16 bits. Dependencies: none. Integration: DTS pinctrl entries pass these packed values to the Renesas driver. Risks/study: the macro is the real ABI contract; altering port size or field placement would break all board data.

## `sources/bpf-next/include/dt-bindings/pinctrl/r7s9210-pinctrl.h`
Purpose: Renesas RZ/A2 pinctrl constants with explicit port names and packers. Important symbols: `PORT0`..`PORTM`, `RZA2_PINS_PER_PORT`, `RZA2_PINMUX`, and `RZA2_PIN`. Dependencies: none. Integration: DTS can either name a pin globally with `RZA2_PIN` or encode mux+pin with `RZA2_PINMUX`. Risks/study: hardware-manual naming is preserved, including the skipped `I` port and note about `PM_0/1` labels.

## `sources/bpf-next/include/dt-bindings/pinctrl/renesas,r9a09g047-pinctrl.h`
Purpose: RZ/G3E-specific pinctrl façade over the shared RZG2L encoding. Important symbols: `RZG3E_P*` port constants plus `RZG3E_PORT_PINMUX` and `RZG3E_GPIO`. Dependencies: includes `rzg2l-pinctrl.h`. Integration: DTS gets SoC-specific port labels while the underlying packed format stays the RZG2L ABI. Risks/study: token-pasting macros (`P##b`) mean callers must use the exact suffix form shown in the header.

## `sources/bpf-next/include/dt-bindings/pinctrl/renesas,r9a09g057-pinctrl.h`
Purpose: RZ/V2H-specific wrapper for the shared RZG2L pin encoding. Important symbols: `RZV2H_P0`..`RZV2H_PB`, `RZV2H_PORT_PINMUX`, and `RZV2H_GPIO`. Dependencies: includes `rzg2l-pinctrl.h`. Integration: DTS uses SoC-local port names but emits the same packed layout expected by the common driver logic. Risks/study: only ports `0-9/A/B` exist here; do not assume other RZ families’ port sets.

## `sources/bpf-next/include/dt-bindings/pinctrl/renesas,r9a09g077-pinctrl.h`
Purpose: Standalone pinmux encoding for Renesas RZ/T2H. Important symbols: `RZT2H_PINS_PER_PORT`, `RZT2H_PORT_PINMUX`, and `RZT2H_GPIO`. Dependencies: none. Integration: DTS pinctrl cells use an 8-pins-per-port layout with function ID shifted into the high 16 bits. Risks/study: unlike nearby Renesas headers, this one does not reuse `rzg2l-pinctrl.h`, so compatibility should not be assumed automatically.

## `sources/bpf-next/include/dt-bindings/pinctrl/rockchip.h`
Purpose: Rockchip generic pinctrl constants for bank-local pin numbers. Important symbols: `RK_PA0`..`RK_PD7` and `RK_FUNC_GPIO`. Dependencies: none. Integration: Rockchip DTS pin groups use these symbolic offsets and function selectors. Risks/study: this header only defines per-bank offsets, not full global pin IDs; meaning comes from the surrounding bank/function tuple.

## `sources/bpf-next/include/dt-bindings/pinctrl/rzg2l-pinctrl.h`
Purpose: Shared Renesas RZ/G2L-family pinmux packing ABI. Important symbols: `RZG2L_PINS_PER_PORT`, `RZG2L_PORT_PINMUX`, and `RZG2L_GPIO`. Dependencies: none. Integration: multiple later Renesas SoC-specific headers wrap these helpers. Risks/study: this is the base encoding contract for several families, so any field-layout change would fan out broadly.

## `sources/bpf-next/include/dt-bindings/pinctrl/rzn1-pinctrl.h`
Purpose: Renesas RZ/N1 pinmux binding constants covering a linearized multi-level mux space. Important symbols: `RZN1_PINMUX(_gpio,_func)`, first-level functions `RZN1_FUNC_*`, second-level functions via `RZN1_FUNC_L2_OFFSET`, MDIO-specific subspaces via `RZN1_FUNC_MDIO_OFFSET`, and `RZN1_FUNC_MAX`. Dependencies: none. Integration: DTS can describe complex mux hierarchies with one flattened numeric function ID. Risks/study: the comments are critical because multiple hardware mux levels are intentionally projected into one enum space; derived hardware programming depends on those ranges and offsets.

## `sources/bpf-next/include/dt-bindings/pinctrl/rzv2m-pinctrl.h`
Purpose: Renesas RZ/V2M pinmux packing helpers. Important symbols: `RZV2M_PINS_PER_PORT`, `RZV2M_PORT_PINMUX`, and `RZV2M_GPIO`. Dependencies: none. Integration: DTS pinctrl nodes encode port/pin/function as a single cell consumed by the driver. Risks/study: 16 pins per port differs from several other Renesas families, so copying values across headers is unsafe.

## `sources/bpf-next/include/dt-bindings/pinctrl/sppctl-sp7021.h`
Purpose: SP7021-specific Sunplus pinctrl function/group IDs. Important symbols: the large ordered `MUXF_*` single-pin function list and `GROP_*` grouped-function list. Dependencies: includes `sppctl.h`. Integration: DTS uses these IDs with the generic Sunplus packing macros from `sppctl.h` to describe pin muxing. Risks/study: comments explicitly say ordering must not change because it mirrors hardware register order and driver array order.

## `sources/bpf-next/include/dt-bindings/pinctrl/sppctl.h`
Purpose: Generic Sunplus pinctrl packing and flag definitions. Important symbols: group type bits (`IOP_G_*`, `SPPCTL_PCTL_G_*`), per-line flags (`SPPCTL_PCTL_L_*`), and `SPPCTL_IOPAD(pin, typ, fun, flg)` packing four 8-bit fields into a 32-bit value. Dependencies: none. Integration: SP7021 and similar DTS files build encoded pad descriptors with these macros. Risks/study: the field layout is the ABI; downstream drivers must unpack exactly as documented.

## `sources/bpf-next/include/dt-bindings/pinctrl/starfive,jh7110-pinctrl.h`
Purpose: JH7110 pinctrl constants for SYS/AON pad numbering and simple GPIO default values. Important symbols: `PAD_GPIO*`, SD/GMAC/QSPI pad IDs, AON pad IDs, plus `GPOUT_*`, `GPOEN_*`, and `GPI_NONE`. Dependencies: none. Integration: DTS references these pad numbers in StarFive JH7110 pinctrl nodes. Risks/study: SYS and AON sections each start numbering from zero, so the consumer must know which controller namespace it is using.

## `sources/bpf-next/include/dt-bindings/pinctrl/stm32-pinfunc.h`
Purpose: STM32 pin function encoding for DTS. Important symbols: mode enums `GPIO`, `AF0`..`AF15`, `ANALOG`, `RSVD`; helper macros `PIN_NO` and `STM32_PINMUX`; and package masks `STM32MP_PKG_*`. Dependencies: none. Integration: STM32 DTS packs port letter, line number, and mode into a single cell, and may gate pins by package variant. Risks/study: port letters are arithmetic on ASCII characters, so valid callers must pass literal `'A'`-style inputs.

## `sources/bpf-next/include/dt-bindings/pinctrl/sun4i-a10.h`
Purpose: Allwinner A10 electrical pinctrl constants. Important symbols: drive strength enums `SUN4I_PINCTRL_*_MA` and pull selectors `SUN4I_PINCTRL_*`. Dependencies: none. Integration: DTS pin configuration nodes use these stable values for drive/pull settings. Risks/study: very small ABI surface, but reused across old Allwinner boards so values are effectively frozen.

## `sources/bpf-next/include/dt-bindings/pmu/exynos_ppmu.h`
Purpose: Exynos PPMU event selector constants. Important symbols: read/write busy cycles, request/data counters, latency events, and v2-specific aliases like `PPMU_V2_RO_DATA_CNT`. Dependencies: none. Integration: DTS or PMU driver tables can use these event IDs when programming performance counters. Risks/study: v1 and v2 event numbers differ for some logically similar metrics; the mixed namespace is intentional and needs hardware-version awareness.

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun20i-d1-ppu.h`
Purpose: Sun20i D1 PPU power-domain IDs. Important symbols: `PD_CPU`, `PD_VE`, `PD_DSP`. Dependencies: none. Integration: DTS power-domain specifiers use these indices against the Allwinner PPU driver. Risks/study: plain small enum; stability matters more than semantics here.

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun55i-a523-pck-600.h`
Purpose: Sun55i A523 PCK-600 power-controller domain IDs. Important symbols: `PD_VE`, `PD_GPU`, `PD_VI`, `PD_VO0/1`, `PD_DE`, `PD_NAND`, `PD_PCIE`. Dependencies: none. Integration: DTS binds subdomains under the PCK-600 controller with these indices. Risks/study: note this is a different controller/domain namespace from the A523 `ppu` header.

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun55i-a523-ppu.h`
Purpose: Sun55i A523 PPU domain IDs. Important symbols: `PD_DSP`, `PD_NPU`, `PD_AUDIO`, `PD_SRAM`, `PD_RISCV`. Dependencies: none. Integration: DTS uses these for the A523 PPU node, separate from PCK-600 domains. Risks/study: same `PD_*` naming pattern across Allwinner headers can be misleading; binding scope is per-controller file.

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun60i-a733-pck-600.h`
Purpose: Sun60i A733 PCK-600 domain IDs. Important symbols: video, display, NPU, GPU, PCIe, USB2, and VO domains. Dependencies: none. Integration: DTS power-domain phandles use these indices against the matching driver. Risks/study: `PD_GPU_TOP` and `PD_GPU_CORE` split the GPU domain, which is useful to remember when reviewing consumer power dependencies.

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun8i-v853-ppu.h`
Purpose: Sun8i V853 PPU domain IDs. Important symbols: `PD_RISCV`, `PD_NPU`, `PD_VE`. Dependencies: none. Integration: DTS uses these small integer selectors with the V853 PPU controller. Risks/study: minimal file, no grouping metadata beyond names.

## `sources/bpf-next/include/dt-bindings/power/amlogic,a4-pwrc.h`
Purpose: Amlogic A4 power-controller IDs. Important symbols: domain IDs for audio, SDIO/eMMC, USB, Ethernet, VOUT, DMC, system wrapper, and AO peripherals. Dependencies: none. Integration: DTS uses these IDs with the A4 power-domain controller. Risks/study: names imply a mix of always-on and main domains; the ABI is just the numeric index.

## `sources/bpf-next/include/dt-bindings/power/amlogic,a5-pwrc.h`
Purpose: Amlogic A5 power-domain IDs. Important symbols: `PWRC_A5_NNA_ID`, audio, SDIO/eMMC, USB, Ethernet, RSA, DMC, `SYS_WRAP`, and `DSPA`. Dependencies: none. Integration: DTS consumers specify these indices for power-domain attachment. Risks/study: simple enum, but domain composition differs from A4/C3 despite similar naming.

## `sources/bpf-next/include/dt-bindings/power/amlogic,c3-pwrc.h`
Purpose: Amlogic C3 power-controller domain IDs. Important symbols: NNA, audio, SD/eMMC/USB/Ethernet, and multimedia blocks like `GE2D`, `CVE`, `GDC_WRAP`, `ISP_TOP`, `MIPI_ISP_WRAP`, `VCODEC`. Dependencies: none. Integration: DTS power-domain specifiers use these IDs. Risks/study: some entries are reserved placeholders (`RESV_SEC`, `RESV0`), so gaps in functional meaning do not imply removable indices.

## `sources/bpf-next/include/dt-bindings/power/amlogic,s6-pwrc.h`
Purpose: Amlogic S6 power-domain IDs. Important symbols: DSPA, decoder blocks, VPU/HDMI, USB, SD/eMMC, GE2D, AMFC, VC9000E, Dewarp, VICP, Ethernet, PCIe, NNA, audio, AUCPU, ADAPT. Dependencies: none. Integration: DTS ties devices to these domains. Risks/study: fairly dense multimedia-focused namespace; keep index stability even if block names evolve.

## `sources/bpf-next/include/dt-bindings/power/amlogic,s7-pwrc.h`
Purpose: Amlogic S7 power-domain IDs. Important symbols: HEVC/VDEC, VPU/HDMI, USB combo, SD/eMMC, GE2D, Ethernet, AUCPU, audio. Dependencies: none. Integration: DTS power domains reference these indices. Risks/study: intentionally smaller than S6/S7D; avoid assuming cross-SoC ordinal matches from shared block names.

## `sources/bpf-next/include/dt-bindings/power/amlogic,s7d-pwrc.h`
Purpose: Amlogic S7D power-domain IDs. Important symbols: codec/HEVC/VDEC, USB, storage, GE2D, AMFC, Ethernet, AUCPU, audio, SRAMA, DMC0/1, DDR. Dependencies: none. Integration: DTS uses these IDs with the S7D power controller. Risks/study: name `PWRC_S7D_SSD_EMMC_C_ID` looks like a probable storage-block naming quirk; ABI still follows the numeric ID.

## `sources/bpf-next/include/dt-bindings/power/amlogic,t7-pwrc.h`
Purpose: Amlogic T7 power-domain IDs. Important symbols: many CPU-adjacent, multimedia, NNA, DDR/DMC/NOC/NIC, DSI/eDP/SPICC, and audio domains. Dependencies: none. Integration: DTS power phandles use these IDs. Risks/study: `PWRC_T7_GDC_ID` and `PWRC_T7_CVE_ID` both map to `18`, so that is an intentional alias or a binding quirk that consumers must treat carefully.

## `sources/bpf-next/include/dt-bindings/power/fsl,imx93-power.h`
Purpose: i.MX93 media-block subdomain IDs. Important symbols: `IMX93_MEDIABLK_PD_MIPI_DSI/CSI`, `PXP`, `LCDIF`, `ISI`. Dependencies: none. Integration: DTS uses these indices for media mix/power-domain specifiers. Risks/study: this is a sub-block namespace, not a top-level SoC domain list.

## `sources/bpf-next/include/dt-bindings/power/imx7-power.h`
Purpose: i.MX7 top-level power-domain IDs. Important symbols: `MIPI_PHY`, `PCIE_PHY`, and `USB_HSIC_PHY`. Dependencies: none. Integration: DTS associates devices with these scarce power islands. Risks/study: only PHY domains are exposed here, so the controller scope is narrow.

## `sources/bpf-next/include/dt-bindings/power/imx8mm-power.h`
Purpose: i.MX8MM top-level and sub-block power-domain IDs. Important symbols: top-level `IMX8MM_POWER_DOMAIN_*`, plus `IMX8MM_VPUBLK_PD_*` and `IMX8MM_DISPBLK_PD_*`. Dependencies: none. Integration: DTS can target either the main GPC-style domains or child-domain controllers for VPU and display. Risks/study: multiple ID spaces coexist in one header; keep the controller context straight when reading DTS.

## `sources/bpf-next/include/dt-bindings/power/imx8mn-power.h`
Purpose: i.MX8MN power-domain IDs for main and display blocks. Important symbols: `HSIOMIX`, `OTG1`, `GPUMIX`, `DISPMIX`, `MIPI`, plus `IMX8MN_DISPBLK_PD_*`. Dependencies: none. Integration: DTS attaches devices to main or display-subblock domains using these values. Risks/study: display subdomain numbering restarts at zero, so it is a distinct namespace.

## `sources/bpf-next/include/dt-bindings/power/imx8mp-power.h`
Purpose: i.MX8MP power-domain IDs across several blocks. Important symbols: many top-level domains plus dedicated sub-block spaces for `HSIOBLK`, `MEDIABLK`, `HDMIBLK`, and `VPUBLK`. Dependencies: none. Integration: DTS and drivers use this header to keep multiple controller-local ID spaces synchronized. Risks/study: this file is dense and multi-namespace; study it alongside the corresponding power-controller nodes rather than as one flat enum.

## `sources/bpf-next/include/dt-bindings/power/imx8mq-power.h`
Purpose: i.MX8MQ main power-domain IDs and VPU subdomains. Important symbols: `IMX8M_POWER_DOMAIN_*` and `IMX8MQ_VPUBLK_PD_G1/G2`. Dependencies: none. Integration: DTS uses top-level domains for major islands and a child VPU-domain namespace for sub-block control. Risks/study: top-level prefix is `IMX8M_` while sub-block prefix is `IMX8MQ_`, which is easy to misread.

## `sources/bpf-next/include/dt-bindings/power/imx8ulp-power.h`
Purpose: i.MX8ULP power-domain IDs. Important symbols: DMA, FlexSPI, USB, USDHC, display, GPU2D/3D, HiFi4, ISI, MIPI, and PXP domains. Dependencies: none. Integration: DTS power-domain properties reference these indices on the i.MX8ULP controller. Risks/study: `USDHC2_USB1` is a combined/shared domain name worth noting during dependency review.

## `sources/bpf-next/include/dt-bindings/power/marvell,mmp2.h`
Purpose: Marvell MMP2/MMP3 power-domain IDs. Important symbols: `MMP2_POWER_DOMAIN_GPU`, `AUDIO`, `MMP3_POWER_DOMAIN_CAMERA`, and `MMP2_NR_POWER_DOMAINS`. Dependencies: none. Integration: DTS uses these indices with the Marvell power-domain provider. Risks/study: mixed `MMP2`/`MMP3` naming in one header is intentional and the count macro fixes ABI cardinality.

## `sources/bpf-next/include/dt-bindings/power/marvell,pxa1908-power.h`
Purpose: Marvell PXA1908 power-domain IDs. Important symbols: VPU, GPU, GPU2D, DSI, ISP, audio. Dependencies: none. Integration: DTS references these IDs for PXA1908 power management. Risks/study: straight enum, but new copyright year suggests newer binding addition.

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt6735-power-controller.h`
Purpose: MT6735 top-level power-domain IDs. Important symbols: modem, connectivity, display, GPU, ISP, VDE, VEN. Dependencies: none. Integration: DTS attaches devices to the SCPSYS controller with these indices. Risks/study: conventional MediaTek domain naming; keep separate from reset-controller enums for the same SoC.

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt6893-power.h`
Purpose: MT6893 power-domain IDs. Important symbols: connection, multiple GPU slices, ISP/IPE, VDEC/VENC, display/MDP/audio/ADSP/camera raw domains, and DP TX. Dependencies: none. Integration: DTS expresses fine-grained MediaTek power dependencies with these indices. Risks/study: several functionally related domains are split very granularly, which matters for driver attachment and clock/power ordering.

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt8188-power.h`
Purpose: MT8188 power-domain IDs. Important symbols: GPU cluster slices, PCIe MAC/PHY, CSIRX, Ethernet, HDMI/DP/eDP, ADSP triplet, audio, VPP/VDO, WPE/VDEC/VENC, image and camera domains. Dependencies: none. Integration: DTS uses these IDs for SCPSYS. Risks/study: names encode subsystem topology; don’t assume contiguous blocks imply shared runtime ownership.

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt8189-power.h`
Purpose: MT8189 power-domain IDs. Important symbols: connectivity/audio/ADSP/MM/ISP/VDE/VEN/camera/MDP/display/DP/CSI/USB/GPU/PCIe and dormant domains. Dependencies: none. Integration: DTS references these indices for power-domain links. Risks/study: `*_DORMANT` names indicate hardware-voter or retention-style semantics rather than simple off/on islands.

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt8196-power.h`
Purpose: MT8196 power-domain IDs across several controller namespaces. Important symbols: direct-control SCPSYS domains, HW-voter SCPSYS domains, and MMPC HW-voter multimedia domains. Dependencies: none. Integration: DTS and drivers must use the right namespace per power provider instance. Risks/study: multiple sections restart numbering at zero, so controller scoping is essential.

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt8365-power.h`
Purpose: MT8365 power-domain IDs. Important symbols: MM, connection, MFG, audio, camera, DSP, VDEC, VENC, APU. Dependencies: none. Integration: DTS uses these indices for MT8365 power management. Risks/study: compact, flat SCPSYS domain list with no subspaces.

## `sources/bpf-next/include/dt-bindings/power/meson-a1-power.h`
Purpose: Meson A1 power-domain IDs. Important symbols: DSPA/B, UART, DMC, I2C, PSRAM, audio blocks, OTP, DMA, SD/eMMC, RAMA/B, IR, SPI controllers, USB, NIC, PDMIN, RSA, and `PWRC_MAX_ID`. Dependencies: none. Integration: DTS uses these IDs with the A1 power controller. Risks/study: numbering starts at 8, implying hardware bit positions rather than dense logical indices; `PWRC_MAX_ID` marks range end.

## `sources/bpf-next/include/dt-bindings/power/meson-axg-power.h`
Purpose: Meson AXG power-domain IDs. Important symbols: VPU, Ethernet memory, audio. Dependencies: none. Integration: DTS attaches AXG devices to these domains. Risks/study: extremely small namespace, likely close to hardware registers.

## `sources/bpf-next/include/dt-bindings/power/meson-g12a-power.h`
Purpose: Meson G12A power-domain IDs. Important symbols: VPU, Ethernet, NNA, ISP. Dependencies: none. Integration: DTS uses these IDs with the G12A power domain controller. Risks/study: flat, dense, no subspaces.

## `sources/bpf-next/include/dt-bindings/power/meson-gxbb-power.h`
Purpose: Meson GXBB power-domain IDs. Important symbols: VPU and Ethernet memory. Dependencies: none. Integration: DTS expresses GXBB domain dependencies with these indices. Risks/study: minimal legacy binding.

## `sources/bpf-next/include/dt-bindings/power/meson-s4-power.h`
Purpose: Meson S4 power-domain IDs. Important symbols: decoder blocks, VPU/HDMI, USB combo, GE2D, Ethernet, demod, audio. Dependencies: none. Integration: DTS uses these indices for the S4 power controller. Risks/study: similar names to newer Amlogic SoCs but distinct numbering.

## `sources/bpf-next/include/dt-bindings/power/meson-sm1-power.h`
Purpose: Meson SM1 power-domain IDs. Important symbols: VPU, NNA, USB, PCIe, GE2D, audio, Ethernet. Dependencies: none. Integration: DTS power-domain phandles use these IDs. Risks/study: straight enum; no subdomain structure.

## `sources/bpf-next/include/dt-bindings/power/meson8-power.h`
Purpose: Meson8 power-domain IDs. Important symbols: VPU, Ethernet memory, audio DSP memory. Dependencies: none. Integration: DTS uses these small indices against the Meson8 power controller. Risks/study: header name differs from guard comment style but functional content is clear.

## `sources/bpf-next/include/dt-bindings/power/mt2701-power.h`
Purpose: MT2701 power-domain IDs. Important symbols: connection, display, MFG, VDEC, ISP, BDP, Ethernet, HIF, IFR_MSC. Dependencies: none. Integration: DTS uses these indices with MT2701 SCPSYS. Risks/study: old-generation MediaTek flat domain list.

## `sources/bpf-next/include/dt-bindings/power/mt2712-power.h`
Purpose: MT2712 power-domain IDs. Important symbols: MM, VDEC, VENC, ISP, audio, USB/USB2, MFG plus three MFG subclusters. Dependencies: none. Integration: DTS attaches blocks to these SCPSYS domains. Risks/study: GPU split across main and `SC1-3` domains is important for dependency modeling.

## `sources/bpf-next/include/dt-bindings/power/mt6765-power.h`
Purpose: MT6765 power-domain IDs. Important symbols: connection, MM, MFG async/core/main, ISP, CAM, VCODEC. Dependencies: none. Integration: DTS references these IDs for MT6765. Risks/study: `MFG_ASYNC` and `MFG_CORE0` show the usual MediaTek GPU domain decomposition.

## `sources/bpf-next/include/dt-bindings/power/mt6795-power.h`
Purpose: MT6795 power-domain IDs. Important symbols: MM, VDEC, VENC, ISP, MJC, audio, GPU async/2D/main, modem. Dependencies: none. Integration: DTS uses these indices against MT6795 SCPSYS. Risks/study: legacy domain naming includes `MJC`, which is easy to forget when auditing consumers.

## `sources/bpf-next/include/dt-bindings/power/mt6797-power.h`
Purpose: MT6797 power-domain IDs. Important symbols: VDEC/VENC/ISP/MM/audio and multiple MFG core slices plus MJC. Dependencies: none. Integration: DTS power-domain specifiers target these IDs. Risks/study: the numbering is flat but semantically grouped; keep GPU slice ordering intact.

## `sources/bpf-next/include/dt-bindings/power/mt7622-power.h`
Purpose: MT7622 power-domain IDs. Important symbols: ETHSYS, HIF0/1, wireless block, audio. Dependencies: none. Integration: DTS uses these indices on the MT7622 power-domain provider. Risks/study: unlike phone/tablet MediaTek SoCs, this network SoC exposes a very small domain set.

## `sources/bpf-next/include/dt-bindings/power/mt7623a-power.h`
Purpose: MT7623A power-domain IDs. Important symbols: connection, Ethernet, HIF, IFR_MSC. Dependencies: none. Integration: DTS links these domains to relevant peripherals. Risks/study: simple enum; naming mirrors MT2701 but with fewer domains.

## `sources/bpf-next/include/dt-bindings/power/mt8167-power.h`
Purpose: MT8167 power-domain IDs. Important symbols: MM, VDEC, ISP, connection, GPU async/2D/main. Dependencies: none. Integration: DTS uses these SCPSYS indices. Risks/study: legacy MediaTek split GPU topology again matters.

## `sources/bpf-next/include/dt-bindings/power/mt8173-power.h`
Purpose: MT8173 power-domain IDs. Important symbols: VDEC, VENC, ISP, MM, `VENC_LT`, audio, USB, MFG async/2D/main. Dependencies: none. Integration: DTS power-domain properties reference these IDs. Risks/study: `VENC_LT` is a dedicated low-tier encoder island and not interchangeable with `VENC`.

## `sources/bpf-next/include/dt-bindings/power/mt8183-power.h`
Purpose: MT8183 power-domain IDs. Important symbols: audio, connection, MFG async/main/core0/core1/2D, display, camera, ISP, VDEC/VENC, VPU top/core0/core1. Dependencies: none. Integration: DTS uses these values for MT8183 SCPSYS. Risks/study: two separate accelerator families (GPU and VPU) share the same domain list.

## `sources/bpf-next/include/dt-bindings/power/mt8186-power.h`
Purpose: MT8186 power-domain IDs. Important symbols: MFG0-3, SSUSB pair, display/image/IPE/camera raw, VENC/VDEC/WPE, connectivity, CSIRX, and ADSP domains. Dependencies: none. Integration: DTS uses these SCPSYS IDs. Risks/study: `CONN_ON` and ADSP multi-domain naming suggest always-on and infrastructure splits.

## `sources/bpf-next/include/dt-bindings/power/mt8192-power.h`
Purpose: MT8192 power-domain IDs. Important symbols: audio/conn, MFG0-6, display/IPE/ISP/ISP2/MDP, VENC/VDEC/VDEC2, camera raw A/B/C. Dependencies: none. Integration: DTS uses these indices for SCPSYS binding. Risks/study: dense flat enum, but camera and GPU domains are highly split.

## `sources/bpf-next/include/dt-bindings/power/mt8195-power.h`
Purpose: MT8195 power-domain IDs. Important symbols: PCIe MAC/PHY/SSUSB, CSI/Ether/ADSP/audio, MFG0-6, VPP/VDO, DP/eDP/HDMI, WPE/VDEC/VENC, image/DIP/IPE/camera. Dependencies: none. Integration: DTS uses these IDs on MT8195. Risks/study: cross-media domain graph is large; the header is the canonical stable index map.

## `sources/bpf-next/include/dt-bindings/power/nvidia,tegra264-bpmp.h`
Purpose: Tegra264 BPMP-managed power-domain IDs. Important symbols: display, audio, XUSB subdomains, four MGBE blocks, VI/VIC/ISP/PVA/GPU. Dependencies: none. Integration: DTS uses these IDs in BPMP power-domain phandles. Risks/study: numbering begins at 1 and reserved holes are documented; that reservation is part of the ABI.

## `sources/bpf-next/include/dt-bindings/power/owl-s500-powergate.h`
Purpose: Actions S500 power-gate IDs. Important symbols: VDE, VCE_SI, USB, CPU2/3, DMA, DS, USB3. Dependencies: none. Integration: DTS expresses power-gated blocks for the owl controller. Risks/study: flat enum likely mirrors SPS hardware order.

## `sources/bpf-next/include/dt-bindings/power/owl-s700-powergate.h`
Purpose: Actions S700 power-gate IDs. Important symbols: VDE, VCE_SI, USB, HDE, DMA, DS, USB3. Dependencies: none. Integration: DTS uses these IDs with the S700 SPS/power-gate driver. Risks/study: nearly the S500 pattern but with `HDE` replacing CPU entries.

## `sources/bpf-next/include/dt-bindings/power/owl-s900-powergate.h`
Purpose: Actions S900 power-gate IDs. Important symbols: GPU_B, VCE, sensor, VDE, HDE, USB3, DDR0/1, DE, NAND, USB2 host lanes. Dependencies: none. Integration: DTS power-domain specifiers use these values. Risks/study: broader multimedia/storage scope than S500/S700.

## `sources/bpf-next/include/dt-bindings/power/px30-power.h`
Purpose: Rockchip PX30 power-domain IDs grouped by voltage domain. Important symbols: core A35 CPU/SCU, logic domains like USB/DDR/SD/crypto/GMAC/VPU/VO/VI/GPU, and `PX30_PD_PMU`. Dependencies: none. Integration: DTS uses these IDs for the PX30 power-domain controller. Risks/study: comments matter because identical numbering is interpreted in different voltage-domain groupings.

## `sources/bpf-next/include/dt-bindings/power/qcom,rpmhpd.h`
Purpose: Qualcomm RPMh power-domain binding constants for generic and platform-specific domain IDs plus performance levels. Important symbols: generic `RPMHPD_*`, many SoC-local aliases, and regulator-like performance levels from retention to super turbo. Dependencies: none. Integration: DTS power-domain specifiers and corner/performance properties both rely on this header. Risks/study: it mixes domain indices and performance-level constants in one ABI header, and many platform sections intentionally alias the generic IDs.

## `sources/bpf-next/include/dt-bindings/power/qcom-rpmpd.h`
Purpose: Qualcomm legacy RPM SMD power-domain binding constants and performance levels. Important symbols: generic `RPMPD_*`, numerous SoC-specific aliases or custom layouts, inclusion of `qcom,rpmhpd.h`, and `RPM_SMD_LEVEL_*` values. Dependencies: includes `qcom,rpmhpd.h` for shared naming context. Integration: DTS uses this for older RPM-managed power domains and allowed performance corners. Risks/study: some SoCs use direct aliases to generic values while others define their own numbering; the mixed model is deliberate ABI baggage.

## `sources/bpf-next/include/dt-bindings/power/r8a7742-sysc.h`
Purpose: Renesas R8A7742 SYSC power-domain interrupt-bit indices. Important symbols: CA15/CA7 CPU and SCU domains, `RGX`, and `ALWAYS_ON`. Dependencies: none. Integration: DTS power-domain specifiers map directly to SYSC interrupt/status bit numbers. Risks/study: comments explicitly say the values match interrupt-bit positions, not arbitrary logical IDs.

## `sources/bpf-next/include/dt-bindings/power/r8a7743-sysc.h`
Purpose: Renesas R8A7743 SYSC domain indices. Important symbols: CA15 CPU0/1, CA15 SCU, `SGX`, and `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these indices for the SYSC provider. Risks/study: same “interrupt bit number” ABI as related R-Car Gen2 headers.

## `sources/bpf-next/include/dt-bindings/power/r8a7744-sysc.h`
Purpose: Renesas R8A7744 SYSC domain indices. Important symbols: CA15 CPU0/1, CA15 SCU, `SGX`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these numbers when referencing SYSC domains. Risks/study: note says RZ/G1N matches RZ/G2M for power domains, which is useful for cross-SoC review.

## `sources/bpf-next/include/dt-bindings/power/r8a7745-sysc.h`
Purpose: Renesas R8A7745 SYSC domain indices. Important symbols: CA7 CPU0/1, `SGX`, CA7 SCU, `ALWAYS_ON`. Dependencies: none. Integration: DTS power-domain phandles use these values. Risks/study: the CA7-only layout differs from CA15-based siblings.

## `sources/bpf-next/include/dt-bindings/power/r8a77470-sysc.h`
Purpose: Renesas R8A77470 SYSC domain indices. Important symbols: CA7 CPU0/1, `SGX`, CA7 SCU, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these bit-position-derived IDs. Risks/study: another compact Gen2-style mapping.

## `sources/bpf-next/include/dt-bindings/power/r8a774a1-sysc.h`
Purpose: Renesas R8A774A1 SYSC domain indices. Important symbols: CA57/CA53 CPU clusters, SCUs, `A3VC`, `3DG_A/B`, `A2VC0/1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these domain numbers against the SYSC power controller. Risks/study: more complex Gen3 layout; CPU cluster and accelerator domains are distinct.

## `sources/bpf-next/include/dt-bindings/power/r8a774b1-sysc.h`
Purpose: Renesas R8A774B1 SYSC domain indices. Important symbols: CA57 CPU0/1, `A3VP`, CA57 SCU, `A3VC`, `3DG_A/B`, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these IDs for power dependencies. Risks/study: reduced domain set compared with A1/E1 variants.

## `sources/bpf-next/include/dt-bindings/power/r8a774c0-sysc.h`
Purpose: Renesas R8A774C0 SYSC domain indices. Important symbols: CA53 CPU0/1, `A3VC`, `3DG_A/B`, CA53 SCU, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS binds devices to these SYSC domains. Risks/study: flat bit-position ABI again.

## `sources/bpf-next/include/dt-bindings/power/r8a774e1-sysc.h`
Purpose: Renesas R8A774E1 SYSC domain indices. Important symbols: full CA57 and CA53 clusters, `A3VP/A3VC`, `3DG_A`..`3DG_E`, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these indices to express fine-grained R-Car H3/M3 power relationships. Risks/study: several 3D GPU slices exist; ordering and gaps matter.

## `sources/bpf-next/include/dt-bindings/power/r8a7779-sysc.h`
Purpose: Renesas R8A7779 SYSC domain indices. Important symbols: ARM1/2/3, `SGX`, `VDP`, `IMP`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these values for the older SYSC driver. Risks/study: unlike later Cortex-A cluster naming, this uses ARM core numbers directly.

## `sources/bpf-next/include/dt-bindings/power/r8a7790-sysc.h`
Purpose: Renesas R8A7790 SYSC domain indices. Important symbols: CA15 and CA7 cores, SCUs, `SH_4A`, `RGX`, `IMP`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these as direct power-area identifiers. Risks/study: mixed CPU/GPU/IMP domains reflect Gen2 topology.

## `sources/bpf-next/include/dt-bindings/power/r8a7791-sysc.h`
Purpose: Renesas R8A7791 SYSC domain indices. Important symbols: CA15 CPU0/1, CA15 SCU, `SH_4A`, `SGX`, `ALWAYS_ON`. Dependencies: none. Integration: DTS references these values in power-domain phandles. Risks/study: compact subset of the broader Gen2 family.

## `sources/bpf-next/include/dt-bindings/power/r8a7792-sysc.h`
Purpose: Renesas R8A7792 SYSC domain indices. Important symbols: CA15 CPU0/1, CA15 SCU, `SGX`, `IMP`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses them for power-area references. Risks/study: same bit-number mapping pattern.

## `sources/bpf-next/include/dt-bindings/power/r8a7793-sysc.h`
Purpose: Renesas R8A7793 SYSC domain indices. Important symbols: CA15 CPU0/1, CA15 SCU, `SH_4A`, `SGX`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these numbers with SYSC. Risks/study: note says R-Car M2-N matches M2-W, useful when comparing SoC support.

## `sources/bpf-next/include/dt-bindings/power/r8a7794-sysc.h`
Purpose: Renesas R8A7794 SYSC domain indices. Important symbols: CA7 CPU0/1, `SH_4A`, `SGX`, CA7 SCU, `ALWAYS_ON`. Dependencies: none. Integration: DTS power domains use these IDs. Risks/study: CA7-only variant again.

## `sources/bpf-next/include/dt-bindings/power/r8a7795-sysc.h`
Purpose: Renesas R8A7795 SYSC domain indices. Important symbols: CA57/CA53 clusters, `A3VP`, `CR7`, `A3VC`, `3DG_A`..`3DG_E`, `A3IR`, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS references these domain IDs for Gen3 power control. Risks/study: very rich accelerator namespace; each number corresponds to documented PWR area bits.

## `sources/bpf-next/include/dt-bindings/power/r8a7796-sysc.h`
Purpose: Renesas R8A7796 SYSC domain indices. Important symbols: CA57/CA53 cores, SCUs, `CR7`, `A3VC`, `3DG_A/B`, `A3IR`, `A2VC0/1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these IDs against SYSC. Risks/study: smaller GPU slice set than R8A7795/R8A774E1.

## `sources/bpf-next/include/dt-bindings/power/r8a77961-sysc.h`
Purpose: Renesas R8A77961 SYSC domain indices. Important symbols: CA57/CA53 clusters, `CR7`, `A3VC`, `3DG_A/B`, `A3IR`, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS power-domain links use these IDs. Risks/study: very similar to R8A7796 with a reduced domain set.

## `sources/bpf-next/include/dt-bindings/power/r8a77965-sysc.h`
Purpose: Renesas R8A77965 SYSC domain indices. Important symbols: CA57 CPU0/1, `A3VP`, `CR7`, `A3VC`, `3DG_A/B`, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these numbers for the power controller. Risks/study: subset part, so copying full R8A7795 assumptions would be wrong.

## `sources/bpf-next/include/dt-bindings/power/r8a77970-sysc.h`
Purpose: Renesas R8A77970 SYSC domain indices. Important symbols: CA53 cluster plus `A2IR0/1`, `A3IR`, `A2DP`, `A2CN`, `A2SC0/1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS power-domain references map to these values. Risks/study: this variant emphasizes peripheral/video domains rather than GPU slices.

## `sources/bpf-next/include/dt-bindings/power/r8a77980-sysc.h`
Purpose: Renesas R8A77980 SYSC domain indices. Important symbols: multiple `A2SC*`, `A2DP*`, CA53 cluster, `A2CN`, `A3VIP*`, `A2IR*`, `CR7`, `A3IR`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these direct IDs. Risks/study: many noncontiguous functional blocks; the comments anchor them to interrupt-bit numbers.

## `sources/bpf-next/include/dt-bindings/power/r8a77990-sysc.h`
Purpose: Renesas R8A77990 SYSC domain indices. Important symbols: CA53 CPU0/1, `CR7`, `A3VC`, `3DG_A/B`, CA53 SCU, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses them for power-area references. Risks/study: compact Gen3-style set.

## `sources/bpf-next/include/dt-bindings/power/r8a77995-sysc.h`
Purpose: Renesas R8A77995 SYSC domain indices. Important symbols: CA53 CPU0, CA53 SCU, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these minimal domain IDs. Risks/study: very small subset device.

## `sources/bpf-next/include/dt-bindings/power/r8a779a0-sysc.h`
Purpose: Renesas R8A779A0 SYSC domain indices based on Power Domain Register numbers, not interrupt bits. Important symbols: hierarchical `A1E*`, `A2E*`, `A3E*`, `3DG_*`, CNN/DSP/IMP/DP/CV/CN/IR/VIP/ISP domains, and `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these PDR numbers for newer Gen4-style SYSC control. Risks/study: this header changes the numbering model versus earlier Renesas files; the comment is essential.

## `sources/bpf-next/include/dt-bindings/power/r8a779f0-sysc.h`
Purpose: Renesas R8A779F0 SYSC PDR-based domain indices. Important symbols: `A1E*`, `A2E*`, `A3E*`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these power-domain numbers with the SYSC driver. Risks/study: the closing comment references `R8A779A0`, which is just a comment mismatch and not a semantic change.

## `sources/bpf-next/include/dt-bindings/power/r8a779g0-sysc.h`
Purpose: Renesas R8A779G0 SYSC PDR-based domain indices. Important symbols: `A1E*`, `A2E*`, `A3E0`, `A33DGA`, `A23DGB`, DSP/IMP/PSC/CV/CN/IR/VIP/ISP/DUL domains, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these indices for the newer SYSC layout. Risks/study: like other PDR-based headers, domain IDs are register numbers, not simple dense enums.

## `sources/bpf-next/include/dt-bindings/power/raspberrypi-power.h`
Purpose: Raspberry Pi firmware power-domain IDs. Important symbols: many firmware-managed peripherals from I2C and video scaler through VPU/HDMI/USB/JPEG/H264/V3D/camera/display blocks plus `ARM`, and `RPI_POWER_DOMAIN_COUNT`. Dependencies: none. Integration: DTS uses these indices against the firmware power-domain provider. Risks/study: comment notes IDs are “firmware interface indices minus one,” which is the key ABI rule.

## `sources/bpf-next/include/dt-bindings/power/renesas,r8a779h0-sysc.h`
Purpose: Renesas R8A779H0 SYSC PDR-based domain indices. Important symbols: `A1E0D0C*`, `A2E0D0`, `A3CR*`, 3D graphics, C4, DSP/IMP/PSC/CV/IMR/VC/CN/CN0/PCI/VIP/ISP/DUL, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these indices for the SYSC controller. Risks/study: large heterogeneous domain map; names embed topology details useful for later driver tracing.

## `sources/bpf-next/include/dt-bindings/power/rk3036-power.h`
Purpose: Rockchip RK3036 power-domain IDs. Important symbols: `MSCH`, `CORE`, `PERI`, `VIO`, `VPU`, `GPU`, `SYS`. Dependencies: none. Integration: DTS power-domain properties reference these IDs. Risks/study: flat enum, one domain per bit/slot.

## `sources/bpf-next/include/dt-bindings/power/rk3066-power.h`
Purpose: Rockchip RK3066 power-domain IDs grouped by voltage domain. Important symbols: A9 core domains, debug/SCU, logic domains like video/VIO/GPU/PERI/CPU/ALIVE, and `RTC`. Dependencies: none. Integration: DTS uses these IDs with the Rockchip PMU/power driver. Risks/study: comments encode voltage-domain grouping, which matters when reading driver logic.

## `sources/bpf-next/include/dt-bindings/power/rk3128-power.h`
Purpose: Rockchip RK3128 power-domain IDs. Important symbols: `CORE`, `VIO`, `VIDEO`, `GPU`, `MSCH`. Dependencies: none. Integration: DTS uses these values for PMU power domains. Risks/study: compact domain map, no CPU-per-core split.

## `sources/bpf-next/include/dt-bindings/power/rk3188-power.h`
Purpose: Rockchip RK3188 power-domain IDs. Important symbols: four A9 cores, debug/SCU, logic domains, and `RTC`. Dependencies: none. Integration: DTS power-domain links reference these indices. Risks/study: same structural pattern as RK3066 with more CPU cores.

## `sources/bpf-next/include/dt-bindings/power/rk3228-power.h`
Purpose: Rockchip RK3228 power-domain IDs. Important symbols: `CORE`, `MSCH`, `BUS`, `SYS`, `VIO`, `VOP`, `VPU`, `RKVDEC`, `GPU`, `PERI`, `GMAC`. Dependencies: none. Integration: DTS uses these indices with the RK3228 power-domain controller. Risks/study: comment calls them “idle id” summary, indicating close mapping to PMU bits.

## `sources/bpf-next/include/dt-bindings/power/rk3288-power.h`
Purpose: Rockchip RK3288 power-domain IDs grouped by voltage domain. Important symbols: A17 cores, SCU/debug/mem, logic domains, GPU, PMU. Dependencies: none. Integration: DTS power-domain properties use these values. Risks/study: `PD_MEM` is a named core-domain entry and easy to miss.

## `sources/bpf-next/include/dt-bindings/power/rk3328-power.h`
Purpose: Rockchip RK3328 power-domain IDs. Important symbols: `CORE`, `GPU`, `BUS`, `MSCH`, `PERI`, `VIDEO`, `HEVC`, `SYS`, `VPU`, `VIO`. Dependencies: none. Integration: DTS references these power islands. Risks/study: simple flat enum.

## `sources/bpf-next/include/dt-bindings/power/rk3366-power.h`
Purpose: Rockchip RK3366 power-domain IDs. Important symbols: A53 cores, logic domains including `RKVDEC`, `WIFIBT`, `VPU`, `GPU`, `ALIVE`, plus `PMU`. Dependencies: none. Integration: DTS uses these indices with the power-domain driver. Risks/study: no SPDX tag is visible, but ABI content is standard dense enum.

## `sources/bpf-next/include/dt-bindings/power/rk3368-power.h`
Purpose: Rockchip RK3368 power-domain IDs for little/big CPU clusters and logic domains. Important symbols: `A53_L*`, `SCU_L`, `A53_B*`, `SCU_B`, logic domains, and two GPU slices. Dependencies: none. Integration: DTS uses these to express cluster-specific power relationships. Risks/study: big.LITTLE split is encoded explicitly, so domain names are topology-significant.

## `sources/bpf-next/include/dt-bindings/power/rk3399-power.h`
Purpose: Rockchip RK3399 power-domain IDs across little core, big core, logic, center, GPU, and PMU domains. Important symbols: cluster-local CPUs/SCUs, many multimedia/peripheral domains, center subdomains like `VCODEC/VDU/RGA/IEP`, and `GPU`. Dependencies: none. Integration: DTS power-domain phandles use these IDs. Risks/study: one of the denser Rockchip maps; several related display and ISP domains are independently switchable.

## `sources/bpf-next/include/dt-bindings/power/rk3568-power.h`
Purpose: Rockchip RK3568 power-domain IDs. Important symbols: per-CPU core domains, `CORE_ALIVE`, `PMU`, `NPU`, `GPU`, and logic/media domains like `VI/VO/RGA/VPU/RKVDEC/RKVENC/PIPE/LOGIC_ALIVE`. Dependencies: none. Integration: DTS attaches devices to these power islands. Risks/study: alive domains are separate from the main functional domains.

## `sources/bpf-next/include/dt-bindings/power/rk3588-power.h`
Purpose: Rockchip RK3588 power-domain IDs across many voltage domains. Important symbols: little and big CPU cores, NPU top/subdomains, GPU, VCODEC/VENC/VDEC, DDR banks, extensive logic domains, and `PMU1`. Dependencies: none. Integration: DTS uses these IDs with the RK3588 PMU. Risks/study: multi-bank DDR/NPU/video partitioning is much finer than older SoCs; keep domain/controller assumptions explicit.

## `sources/bpf-next/include/dt-bindings/power/rockchip,rk3528-power.h`
Purpose: Rockchip RK3528 power-domain IDs. Important symbols: `PMU`, `BUS`, `DDR`, `MSCH`, `GPU`, and logic video domains `RKVDEC/RKVENC/VO/VPU`. Dependencies: none. Integration: DTS power-domain attachments use these values. Risks/study: compact modern Rockchip layout.

## `sources/bpf-next/include/dt-bindings/power/rockchip,rk3562-power.h`
Purpose: Rockchip RK3562 power-domain IDs. Important symbols: per-CPU domains, `CORE_ALIVE`, `PMU/PMU_ALIVE`, `NPU`, `GPU`, and logic domains `DDR/VEPU/VDPU/VI/VO/RGA/PHP/LOGIC_ALIVE`. Dependencies: none. Integration: DTS uses these indices with the RK3562 power-domain driver. Risks/study: explicit `PMU_ALIVE` and `LOGIC_ALIVE` are distinct from the main PMU/logic domains.

## `sources/bpf-next/include/dt-bindings/power/rockchip,rk3576-power.h`
Purpose: Rockchip RK3576 power-domain IDs. Important symbols: NPU top/subdomains, GPU, and many logic/media/storage/connectivity domains. Dependencies: none. Integration: DTS uses these IDs to describe power-domain dependencies. Risks/study: no CPU domains appear here, so this controller scope is narrower than RK356x/RK3588.

## `sources/bpf-next/include/dt-bindings/power/rockchip,rv1126-power.h`
Purpose: Rockchip RV1126 power-domain IDs. Important symbols: per-CPU domains, PMU/PMU_ALIVE, NPU, VEPU, and logic domains `VI/VO/ISPP/VDPU/CRYPTO/DDR/NVM/SDIO/USB/LOGIC_ALIVE`. Dependencies: none. Integration: DTS power-domain bindings use these values. Risks/study: AI/video blocks are split cleanly across NPU/VEPU/VDPU/ISPP.

## `sources/bpf-next/include/dt-bindings/power/rockchip,rv1126b-power-controller.h`
Purpose: RV1126B-specific additional power-domain IDs. Important symbols: `RV1126B_PD_NPU`, `RV1126B_PD_VDO`, `RV1126B_PD_AIISP`. Dependencies: none. Integration: DTS can use these with an RV1126B-specific controller/provider. Risks/study: only a tiny subset is exposed, implying extension or specialization rather than full SoC coverage.

## `sources/bpf-next/include/dt-bindings/power/starfive,jh7110-pmu.h`
Purpose: StarFive JH7110 PMU domain IDs. Important symbols: main domains `SYSTOP`, `CPU`, `GPUA`, `VDEC`, `VOUT`, `ISP`, `VENC`, and AON domains `DPHY_TX/RX`. Dependencies: none. Integration: DTS references these IDs against main and AON PMU providers. Risks/study: main and AON domain spaces are separate and both start at zero.

## `sources/bpf-next/include/dt-bindings/power/summit,smb347-charger.h`
Purpose: SMB347/SMB3xx charger binding constants. Important symbols: thermal compensation mode, charge-enable control mode, and INOK/SYSOK polarity selectors. Dependencies: none. Integration: DTS charger nodes use these values for configuration properties. Risks/study: small but behaviorally important enums because they affect charge safety/control wiring interpretation.

## `sources/bpf-next/include/dt-bindings/power/tegra186-powergate.h`
Purpose: Tegra186 power-domain IDs. Important symbols: audio, display variants, ISP/NVDEC/NVJPG/MPE/PCX/SAX/VE/VIC/XUSB blocks, `GPU`, and `MAX`. Dependencies: none. Integration: DTS uses these numeric IDs with Tegra powergate/BPMP-style providers. Risks/study: `GPU` jumps to `43`, so indices are hardware-defined rather than dense logical numbering.

## `sources/bpf-next/include/dt-bindings/power/tegra194-powergate.h`
Purpose: Tegra194 power-domain IDs. Important symbols: display, media, XUSB, multiple PCIe controllers, PVA/DLA/CV, GPU, and `MAX`. Dependencies: none. Integration: DTS power-domain references use these IDs. Risks/study: `MAX` equals the highest used ID, not count; there is also a numbering hole at `20`.

## `sources/bpf-next/include/dt-bindings/power/tegra234-powergate.h`
Purpose: Tegra234 power-domain IDs. Important symbols: OFA, audio, display, many PCIe/XUSB/MGBE blocks, ISP/NVDEC/NVJPG/NVENC/VI/VIC/PVA/DLA/CV/GPU. Dependencies: none. Integration: DTS uses these unsigned IDs for power-domain attachment. Risks/study: values carry `U` suffixes, reinforcing that they are fixed ABI constants, not flags.

## `sources/bpf-next/include/dt-bindings/power/thead,th1520-power.h`
Purpose: TH1520 power-domain IDs. Important symbols: audio, VDEC, NPU, VENC, GPU, DSP0, DSP1. Dependencies: none. Integration: DTS uses these values with the TH1520 power controller. Risks/study: simple flat enum.

## `sources/bpf-next/include/dt-bindings/power/xlnx-zynqmp-power.h`
Purpose: ZynqMP firmware power-domain IDs. Important symbols: RPU, R5 TCMs, USB/TTC/SATA/Ethernet/UART/SPI/I2C/SD/DP/GDMA/ADMA/NAND/QSPI/GPIO/CAN/GPU/PCIe. Dependencies: none. Integration: DTS power domains map onto the Xilinx firmware/PM API identifiers. Risks/study: numbering is sparse and firmware-defined, so treat it as externally owned ABI.

## `sources/bpf-next/include/dt-bindings/pwm/pwm.h`
Purpose: Generic PWM binding flags. Important symbols: `PWM_POLARITY_INVERTED`. Dependencies: none. Integration: DTS PWM specifiers append this flag in the standard flags cell. Risks/study: intentionally tiny shared ABI; many bindings assume this exact bit layout.

## `sources/bpf-next/include/dt-bindings/pwm/raspberrypi,firmware-poe-pwm.h`
Purpose: Raspberry Pi firmware-exposed PoE PWM channel IDs. Important symbols: `RASPBERRYPI_FIRMWARE_PWM_POE` and `RASPBERRYPI_FIRMWARE_PWM_NUM`. Dependencies: none. Integration: DTS can reference the firmware PWM provider using this single channel ID. Risks/study: one-channel ABI only.

## `sources/bpf-next/include/dt-bindings/regulator/active-semi,8865-regulator.h`
Purpose: ACT8865 regulator mode constants. Important symbols: `ACT8865_REGULATOR_MODE_FIXED`, `NORMAL`, `LOWPOWER`. Dependencies: none. Integration: DTS regulator nodes use these in `regulator-initial-mode` or allowed-mode properties. Risks/study: comments document that “normal” applies to LDOs while “fixed” is DCDC-specific, so drivers must validate per regulator type.

## `sources/bpf-next/include/dt-bindings/regulator/active-semi,8945a-regulator.h`
Purpose: ACT8945A regulator mode constants. Important symbols: `FIXED`, `NORMAL`, `LOWPOWER`. Dependencies: none. Integration: DTS regulator properties use these mode IDs. Risks/study: same semantics as ACT8865 but separate binding namespace.

## `sources/bpf-next/include/dt-bindings/regulator/dlg,da9063-regulator.h`
Purpose: DA9063 buck mode constants. Important symbols: `SLEEP`, `SYNC`, `AUTO`. Dependencies: none. Integration: DTS regulator mode properties use these values. Risks/study: vendor-specific meaning comes from the datasheet; numeric reuse across vendors is not meaningful.

## `sources/bpf-next/include/dt-bindings/regulator/dlg,da9121-regulator.h`
Purpose: DA9121 regulator mode and ripple-cancel constants. Important symbols: force-PFM/PWM/auto modes and ripple-cancel levels `NONE/SMALL/MID/LARGE`. Dependencies: none. Integration: DTS can configure both operating mode and ripple-cancel behavior. Risks/study: two independent enum sets share the file; match property to enum carefully.

## `sources/bpf-next/include/dt-bindings/regulator/dlg,da9211-regulator.h`
Purpose: DA9211 buck mode constants. Important symbols: `SLEEP`, `SYNC`, `AUTO`. Dependencies: none. Integration: DTS regulator properties use these values. Risks/study: straight vendor-specific mode enum.

## `sources/bpf-next/include/dt-bindings/regulator/maxim,max77802.h`
Purpose: MAX77802 regulator operating modes. Important symbols: `MAX77802_OPMODE_LP` and `MAX77802_OPMODE_NORMAL`. Dependencies: none. Integration: DTS regulator nodes use these values for mode properties. Risks/study: unusual numeric values `1` and `3` imply direct register encodings rather than dense logical enums.

## `sources/bpf-next/include/dt-bindings/regulator/mediatek,mt6360-regulator.h`
Purpose: MT6360 BUCK/LDO operating-mode constants. Important symbols: `MT6360_OPMODE_NORMAL`, `LP`, `ULP`. Dependencies: none. Integration: DTS regulator mode properties use these values. Risks/study: normal mode is encoded as `0`, so zero-initialized defaults can matter.

## `sources/bpf-next/include/dt-bindings/regulator/mediatek,mt6397-regulator.h`
Purpose: MT6397 buck mode constants. Important symbols: `AUTO` and `FORCE_PWM`. Dependencies: none. Integration: DTS regulator mode properties reference these values. Risks/study: concise two-state enum likely maps directly to hardware mode bits.

## `sources/bpf-next/include/dt-bindings/regulator/nxp,pca9450-regulator.h`
Purpose: PCA9450 buck mode constants. Important symbols: `PCA9450_BUCK_MODE_AUTO` and `FORCE_PWM`. Dependencies: none. Integration: DTS regulator nodes use these values in standard regulator mode properties. Risks/study: scoped to PCA9450A/B/C family only.

## `sources/bpf-next/include/dt-bindings/regulator/qcom,rpmh-regulator.h`
Purpose: Qualcomm RPMh regulator operating-mode constants. Important symbols: `RPMH_REGULATOR_MODE_RET/LPM/AUTO/HPM` with detailed comment semantics per regulator class. Dependencies: none. Integration: DTS regulator properties for RPMh-managed LDO/SMPS/BOB regulators use these values. Risks/study: the long comment is the real study aid because supported modes differ by regulator type.

## `sources/bpf-next/include/dt-bindings/regulator/richtek,rt5190a-regulator.h`
Purpose: RT5190A BUCK/LDO mode constants. Important symbols: `RT5190A_OPMODE_AUTO` and `FPWM`. Dependencies: none. Integration: DTS regulator mode properties use these values. Risks/study: small vendor-specific enum.

## `sources/bpf-next/include/dt-bindings/regulator/samsung,s2mpg10-regulator.h`
Purpose: Samsung S2MPG10/S2MPG11 external-control signal selectors for regulators. Important symbols: `S2MPG10_EXTCTRL_*`, `S2MPG11_EXTCTRL_*`, with comments listing which regulators support which signals. Dependencies: none. Integration: DTS can hand control of specific regulators to external pins/signals rather than software. Risks/study: this is not a mode enum; it is a mux over external enable sources, and support differs substantially between regulators and PMIC generations.

## `sources/bpf-next/include/dt-bindings/regulator/st,stm32mp13-regulator.h`
Purpose: STM32MP13 SCMI voltage-domain IDs. Important symbols: internal regulator IDs, STPMIC1 regulator IDs, and external regulator slots `REGU0-4`. Dependencies: none. Integration: DTS SCMI-regulator consumers use these numeric domain IDs with the SCMI protocol provider. Risks/study: this is closer to a voltage-domain ID map than a “mode” header; keep it separate from normal regulator-mode bindings.

## `sources/bpf-next/include/dt-bindings/regulator/st,stm32mp15-regulator.h`
Purpose: STM32MP15 SCMI voltage-domain IDs. Important symbols: internal regulators, STPMIC1 rails, `VREFBUF`, and external regulator slots. Dependencies: none. Integration: DTS SCMI regulator references use these IDs. Risks/study: similar to the MP13 header but with a different numbering/layout, so they are not interchangeable.

## `sources/bpf-next/include/dt-bindings/regulator/st,stm32mp25-regulator.h`
Purpose: STM32MP25 SCMI voltage-domain IDs. Important symbols: many internal `VDDIO*` domains, STPMIC2 buck/LDO rails, and external `REGU0-4`. Dependencies: none. Integration: DTS uses these SCMI IDs to talk about voltage providers rather than direct PMIC registers. Risks/study: broadest STM32 SCMI regulator namespace here; note STPMIC2 replaces STPMIC1.

## `sources/bpf-next/include/dt-bindings/regulator/ti,tps62864.h`
Purpose: TPS62864 regulator mode constants. Important symbols: `TPS62864_MODE_NORMAL` and `FPWM`. Dependencies: none. Integration: DTS regulator mode properties use these values. Risks/study: two-state, direct, vendor-specific enum.

## `sources/bpf-next/include/dt-bindings/reset/actions,s500-reset.h`
Purpose: Actions S500 reset-line IDs. Important symbols: a long flat list grouped implicitly by subsystem, covering DMA/storage/display/camera/audio/USB/UART/SPI/I2C/Ethernet/watchdog/debug. Dependencies: none. Integration: DTS reset-controller consumers pass these IDs to assert/deassert specific S500 reset lines. Risks/study: numbering is dense and hardware-facing; preserve exact IDs.

## `sources/bpf-next/include/dt-bindings/reset/actions,s700-reset.h`
Purpose: Actions S700 reset-line IDs. Important symbols: audio, CSI/DE/DSI/GPIO, I2C, key, LCD, SI, SPI, and UART resets. Dependencies: none. Integration: DTS reset references use these values. Risks/study: simple flat controller-local namespace.

## `sources/bpf-next/include/dt-bindings/reset/actions,s900-reset.h`
Purpose: Actions S900 reset-line IDs. Important symbols: chip/core memory, display, GPU, I2C, NAND/SD/SPI/UART, USB, audio, GIC, DDR, and Ethernet resets. Dependencies: none. Integration: DTS reset consumers use these IDs with the S900 reset controller. Risks/study: large but still flat enum; naming often matches whole IP blocks rather than clock domains.

## `sources/bpf-next/include/dt-bindings/reset/airoha,en7523-reset.h`
Purpose: Airoha EN7523 reset-line IDs. Important symbols: resets are grouped by comment into `RST_CTRL2` then `RST_CTRL1`, covering XPON/XSI/NPU/audio/HSI/WDMA/WOE/TDMA/PCIe/USB/etc. Dependencies: none. Integration: DTS reset consumers use these IDs on the EN7523 reset controller. Risks/study: numeric sequence crosses register-bank boundaries, so comments are important for correlating IDs to hardware registers.

## `sources/bpf-next/include/dt-bindings/reset/airoha,en7581-reset.h`
Purpose: Airoha EN7581 reset-line IDs. Important symbols: extended EN7523-style list with extra UART/I2C/eMMC/SOE/PCIe2/XFP/USB host P1/U3 PHY resets. Dependencies: none. Integration: DTS uses these IDs against the EN7581 reset controller. Risks/study: like EN7523, IDs span multiple register banks in one flat namespace.

## `sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr-a10.h`
Purpose: Arria10 reset-manager IDs. Important symbols: grouped by hardware register sections (`MPUMODRST`, `PER0MODRST`, `PER1MODRST`, `BRGMODRST`, `SYSMODRST`, `COLDMODRST`, `NRSTMODRST`, `DBGMODRST`). Dependencies: none. Integration: DTS reset-controller clients use these numeric offsets/bit positions. Risks/study: IDs intentionally jump by register block base (`32`, `64`, `96`, etc.), so they are more like flattened register bit coordinates than dense enums.

## `sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr-a10sr.h`
Purpose: Arria10 System Resource (MAX5) peripheral reset IDs. Important symbols: ENET_HPS, PCIE, FILE, BQSPI, USB, and `A10SR_RESET_NUM`. Dependencies: none. Integration: DTS uses these IDs with the auxiliary reset provider. Risks/study: very small, independent namespace from the main Arria10 reset manager.

## `sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr-s10.h`
Purpose: Stratix10 reset-manager IDs. Important symbols: grouped CPU, peripheral, bridge, cold, debug, and TAP resets with block-based numbering. Dependencies: none. Integration: DTS reset consumers use these IDs on the S10 reset manager. Risks/study: same flattened register/bit model as Arria10, but with more cores and newer peripherals like I3C.

## `sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr.h`
Purpose: Legacy Altera reset-manager IDs. Important symbols: CPU/L2, peripheral, DMAIF, bridge, and misc/cold resets. Dependencies: none. Integration: DTS binds reset consumers to these controller-local IDs. Risks/study: several IDs correspond to bridges or cold-reset logic rather than leaf IP blocks.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,c3-reset.h`
Purpose: Amlogic C3 reset-line IDs partitioned by reset register bank. Important symbols: register-bank comments `RESET0`..`RESET5`, and IDs for USB, MIPI, GE2D, DDR/DOS/NNA/ISP/VC9000E, buses, UART/I2C/PWM/SD/eMMC, and bridge/NIC resets. Dependencies: none. Integration: DTS uses these IDs with the C3 reset controller. Risks/study: there is an alias/overlap at value `106` (`RESET_CVE_NIC_GE2D` and `RESET_CVE_NIC_DW`), so review consumers with that in mind.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-a1-audio-reset.h`
Purpose: Meson A1 audio-subsystem reset IDs. Important symbols: `AUD_RESET_*` for main audio pipelines and `AUD_VAD_RESET_*` for VAD-related blocks. Dependencies: none. Integration: DTS reset consumers inside the audio complex use these controller-local IDs. Risks/study: two distinct namespaces restart at zero in one file, so they must belong to different reset providers.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-a1-reset.h`
Purpose: Meson A1 top-level reset IDs grouped by register bank. Important symbols: PSRAM, pad/temp/audio/I2C/USB/RSA/DMC/GIC/UART/ROM/SPIFC and more across `RESET0` and `RESET1`; `RESET2` is currently empty. Dependencies: none. Integration: DTS reset consumers use these IDs with the A1 reset controller. Risks/study: explicit holes and commented ranges imply hardware-reserved slots that should not be collapsed.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-axg-audio-arb.h`
Purpose: Meson AXG audio arbiter channel IDs. Important symbols: `AXG_ARB_TODDR_*` and `FRDDR_*`. Dependencies: none. Integration: DTS can identify DMA reader/writer channels in the AXG audio fabric. Risks/study: this is not a reset header despite path/name grouping; it is a channel-index ABI.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-axg-reset.h`
Purpose: Meson AXG reset-line IDs grouped by `RESET0`..`RESET7`. Important symbols: HIU/PCIe/DDR/VIU/VENC/GIC/USB/ETH/MMC/audio/MIPI/I2C/UART/SPI and USB DDR pipeline resets. Dependencies: none. Integration: DTS reset-controller consumers pass these IDs to the AXG reset provider. Risks/study: explicit sparse ranges show direct register-bit mapping.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-g12a-audio-reset.h`
Purpose: Meson G12A/SM1 audio reset IDs. Important symbols: TDM/PDM, TODDR/FRDDR, SPDIF, EQ/DRC, resample, DDR arbiter, power detect, HDMI TX, plus SM1-only tail entries. Dependencies: none. Integration: DTS reset consumers within the audio subsystem use these IDs. Risks/study: later IDs are marked “SM1 added resets,” so not every consumer applies across all compatibles.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-g12a-reset.h`
Purpose: Meson G12A reset-line IDs grouped by banks. Important symbols: DOS/VIU/VENC/PCIe/USB/DDR/audio/NNA/HDMI/MIPI/GE2D/DEMUX/I2C/UART/SPIFC and many DMC pipeline resets. Dependencies: none. Integration: DTS uses these IDs for the reset controller. Risks/study: the file mixes leaf-IP resets and interconnect/pipeline resets; comments on unsupported variants are absent here, unlike the i.MX reset headers.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-gxbb-reset.h`
Purpose: Meson GXBB reset-line IDs. Important symbols: many media/display/USB/CPU/audio/peripheral resets across `RESET0`..`RESET7`. Dependencies: none. Integration: DTS reset-controller consumers use these values. Risks/study: older Meson naming includes several media pipeline blocks (`DOS_RESET`, `AFIFO2`, `MALI_CAPB3`) that are easy to confuse with clocks rather than resets.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-s4-reset.h`
Purpose: Meson S4 reset-line IDs grouped by banks. Important symbols: USB, HDMI/video pipeline, audio/MALI/DDR/DOS, IR/SPICC/RSA/SPIFC/SARADC, UART/I2C/SD/eMMC, and bridge/pipeline/NIC resets. Dependencies: none. Integration: DTS uses these IDs with the S4 reset controller. Risks/study: later bank contains several bridge/pipeline resets, so not all IDs correspond to standalone IP blocks.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson8b-clkc-reset.h`
Purpose: Meson8B clock-controller local reset IDs. Important symbols: A5 soft/global resets, L2/SCU/bridges, and video divider reset lines. Dependencies: none. Integration: DTS consumers use these when the clock controller exposes reset functionality. Risks/study: this namespace is distinct from the larger Meson8B top-level reset controller.

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson8b-reset.h`
Purpose: Meson8B top-level reset IDs. Important symbols: media decode blocks, USB/DDR/audio/GE2D/MALI, CPU/debug, PLL resets, and peripheral resets. Dependencies: none. Integration: DTS reset references use these numbers. Risks/study: multiple reset banks and many holes reflect hardware register layout.

## `sources/bpf-next/include/dt-bindings/reset/aspeed,ast2700-scu.h`
Purpose: AST2700 SCU reset IDs for two SoC instances. Important symbols: `SCU0_RESET_*` for SOC0 high-bandwidth blocks and `SCU1_RESET_*` for SOC1 peripherals/MCUs/I3C/UART/USB. Dependencies: none. Integration: DTS reset consumers must target the correct SCU provider and use the matching namespace. Risks/study: two separate provider spaces share one header and both start at zero.

## `sources/bpf-next/include/dt-bindings/reset/axg-aoclkc.h`
Purpose: AXG always-on clock/reset block reset IDs. Important symbols: remote, I2C master/slave, UART1/2, IR blaster resets. Dependencies: none. Integration: DTS uses these IDs with the AO clock/reset provider. Risks/study: small AO-local namespace distinct from the main AXG reset controller.

## `sources/bpf-next/include/dt-bindings/reset/bcm63268-reset.h`
Purpose: BCM63268 reset-line IDs plus terminal reset source bits. Important symbols: SPI/IPSEC/EPHY/SAR/USB/PCM/PCIe/WLAN/GPHY resets and `TRST_SW/HW/POR`. Dependencies: none. Integration: DTS reset-controller consumers use these IDs. Risks/study: final `TRST_*` entries are semantically different from block resets and likely represent reset cause/control bits.

## `sources/bpf-next/include/dt-bindings/reset/bcm6328-reset.h`
Purpose: BCM6328 reset-line IDs. Important symbols: SPI/EPHY/SAR/ENETSW/USB/PCM/PCIe resets. Dependencies: none. Integration: DTS references these IDs on the BCM6328 reset controller. Risks/study: compact flat mapping.

## `sources/bpf-next/include/dt-bindings/reset/bcm6358-reset.h`
Purpose: BCM6358 reset-line IDs. Important symbols: SPI, ENET, MPI, EPHY, SAR, USBH, PCM, ADSL. Dependencies: none. Integration: DTS uses these values for reset phandles. Risks/study: sparse numbering indicates direct hardware bit positions.

## `sources/bpf-next/include/dt-bindings/reset/bcm6362-reset.h`
Purpose: BCM6362 reset-line IDs. Important symbols: SPI/IPSEC/EPHY/SAR/ENETSW/USBD/USBH/PCM/PCIe/WLAN/FAP resets. Dependencies: none. Integration: DTS reset-controller consumers use these numbers. Risks/study: flat, legacy Broadcom mapping.

## `sources/bpf-next/include/dt-bindings/reset/bcm6368-reset.h`
Purpose: BCM6368 reset-line IDs. Important symbols: SPI/MPI/IPSEC/EPHY/SAR/SWITCH/USBD/USBH/PCM. Dependencies: none. Integration: DTS references these reset IDs. Risks/study: sparse and simple.

## `sources/bpf-next/include/dt-bindings/reset/bitmain,bm1880-reset.h`
Purpose: BM1880 reset-line IDs. Important symbols: AP, DDR, video/JPEG/VPP, TPU, USB/Ethernet/storage, I2S/UART/I2C/PWM/SPI/GPIO/EFUSE/WDT/ROM/SPIC resets. Dependencies: none. Integration: DTS reset-controller consumers use these values. Risks/study: wide subsystem coverage in a dense enum.

## `sources/bpf-next/include/dt-bindings/reset/bt1-ccu.h`
Purpose: Baikal-T1 CCU reset IDs for AXI and SYS domains. Important symbols: `CCU_AXI_*` and `CCU_SYS_*` namespaces. Dependencies: none. Integration: DTS uses these IDs with separate reset providers or controller blocks inside the CCU. Risks/study: the two namespaces both start at zero, so provider context matters.

## `sources/bpf-next/include/dt-bindings/reset/canaan,k230-rst.h`
Purpose: Canaan K230 reset-line IDs. Important symbols: CPU, AI/VPU, storage/USB/SPI/security/DMA/ISP/DPU/GPU/audio/timers/watchdogs/UART/I2C/CSI and more. Dependencies: none. Integration: DTS reset consumers use these dense IDs on the K230 reset controller. Risks/study: this is a broad SoC-wide namespace; several resets are bus/interface-specific rather than whole-IP resets.

## `sources/bpf-next/include/dt-bindings/reset/cix,sky1-s5-system-control.h`
Purpose: CIX SKY1 S5 system-control reset IDs. Important symbols: PM/sensor resets, large S0-domain groups for DDR/GIC/GPU/NPU/VPU/ISP/DPU/DP/audio/CSI/GMAC/PCIe/USB PHY/controllers, and RCSU reset groups. Dependencies: none. Integration: DTS reset references use these IDs with the SKY1 S5 system-control provider(s). Risks/study: very large flat namespace spanning different logical reset groups; comments are required to understand ownership.

## `sources/bpf-next/include/dt-bindings/reset/cix,sky1-system-control.h`
Purpose: CIX SKY1 FCH/system-control reset IDs. Important symbols: function resets for I3C/UART/timer, APB resets for DMA/UART/SPI/I2C/GPIO, and XSPI resets. Dependencies: none. Integration: DTS reset-controller consumers use these IDs for the FCH block. Risks/study: names encode reset domain (`FUNC`, `APB`, `SYS`), which likely implies different side effects.

## `sources/bpf-next/include/dt-bindings/reset/cortina,gemini-reset.h`
Purpose: Cortina Gemini reset-line IDs. Important symbols: DRAM/flash/IDE/RAID/security/GMAC/PCI/USB/DMAC/APB/LPC/LCD/RTC/UART/SSP/GPIO/watchdog/SATA/TVC/CPU1/global. Dependencies: none. Integration: DTS uses these IDs with the Gemini reset controller. Risks/study: old-style monolithic reset map including a `GLOBAL` reset.

## `sources/bpf-next/include/dt-bindings/reset/delta,tn48m-reset.h`
Purpose: Delta TN48M CPLD-exposed reset IDs. Important symbols: resets for two CPUs, switch MAC, two PHYs, and PoE. Dependencies: none. Integration: DTS can control platform-level board resets via the CPLD GPIO/reset driver. Risks/study: this is board-specific, not SoC-wide.

## `sources/bpf-next/include/dt-bindings/reset/econet,en751221-scu.h`
Purpose: Econet EN751221 SCU reset-line IDs. Important symbols: XPON/FE/QDMA/crypto/SAR/UART/GDMA/I2C/PCIe/USB/XSI/GFAST/DMT and other telecom/network blocks. Dependencies: none. Integration: DTS reset consumers use these IDs against the EN751221 reset controller. Risks/study: dense flat enum; several names indicate line-card or DSL-specific datapaths.

## `sources/bpf-next/include/dt-bindings/reset/eswin,eic7700-reset.h`
Purpose: ESWIN EIC7700 reset-line IDs. Important symbols: an extensive SoC-wide namespace covering NOCs, GPU/DSP/D2D/DDR/TCU/NPU/HSP/PCIe/I2C/UART/SSI/WDT/U84/SCPU/LPCPU/video/display/security/timers and many fabric resets. Dependencies: none. Integration: DTS reset-controller consumers use these indices for fine-grained control. Risks/study: very large ABI surface with many interconnect resets; names often encode reset domain (`AXI`, `CFG`, `PRST`, `ARST`, `CORE`) and that detail matters.

## `sources/bpf-next/include/dt-bindings/reset/fsl,imx8ulp-sim-lpav.h`
Purpose: i.MX8ULP LPAV reset IDs. Important symbols: HiFi4 debug/core/stall and DSI byte/esc/dpi resets. Dependencies: none. Integration: DTS reset consumers within the LPAV subsystem use these values. Risks/study: includes a runstall control alongside true resets, similar to some other NXP reset headers.

## `sources/bpf-next/include/dt-bindings/reset/g12a-aoclkc.h`
Purpose: G12A always-on clock/reset block reset IDs. Important symbols: IR in/out, UART/UART2, I2C master/slave, SAR ADC. Dependencies: none. Integration: DTS uses these IDs with the AO reset provider. Risks/study: small AO-local namespace.

## `sources/bpf-next/include/dt-bindings/reset/gxbb-aoclkc.h`
Purpose: GXBB always-on clock/reset block reset IDs. Important symbols: remote, I2C master/slave, UART1/2, IR blaster. Dependencies: none. Integration: DTS reset references use these IDs with the AO clock controller. Risks/study: dual-license boilerplate is long, but ABI content is just six AO reset indices.

## `sources/bpf-next/include/dt-bindings/reset/hisi,hi6220-resets.h`
Purpose: Hi6220 reset constants spanning peripheral reset registers plus media/AO blocks. Important symbols: many `PERIPH_RST*` values encoded as register-bank-prefixed hex-like IDs, plus `MEDIA_*` and `AO_*` indices. Dependencies: none. Integration: DTS/reset drivers use these values to target reset bits across multiple reset domains. Risks/study: IDs like `0x300` are composite encodings of bank and bit rather than small dense integers.

## `sources/bpf-next/include/dt-bindings/reset/imx7-reset.h`
Purpose: i.MX7 reset-line IDs. Important symbols: A7 core/debug/ETM/L2 resets, M4 resets, HSIC/USB PHY, MIPI PHY, PCIe logical controls, DDRC resets, and `IMX7_RESET_NUM`. Dependencies: none. Integration: DTS reset consumers use these indices with the SRC/reset provider. Risks/study: several entries are control/stall-like lines (`PCIE_CTRL_APPS_EN/TURNOFF`) rather than pure reset wires.

## `sources/bpf-next/include/dt-bindings/reset/imx8mp-reset-audiomix.h`
Purpose: i.MX8MP AudioMix-local reset IDs. Important symbols: EARC reset, EARC PHY reset, and DSP runstall. Dependencies: none. Integration: DTS reset consumers inside the AudioMix block use these values. Risks/study: includes runstall, so semantics are broader than simple reset assertion.

## `sources/bpf-next/include/dt-bindings/reset/imx8mp-reset.h`
Purpose: i.MX8MP top-level reset IDs. Important symbols: A53 core/debug/ETM/L2 resets, M7 reset, USB/PCIe/HDMI/media/GPU/VPU/NOC resets, and `RESET_NUM`. Dependencies: none. Integration: DTS references these IDs for SRC-managed reset lines. Risks/study: several entries are controller enables or turnoff controls rather than pure reset lines, consistent with NXP SRC bindings.

## `sources/bpf-next/include/dt-bindings/reset/imx8mq-reset.h`
Purpose: i.MX8MQ-family reset IDs with variant notes for i.MX8MM/i.MX8MN. Important symbols: A53 resets, USB/MIPI/PCIe/HDMI/display/GPU/VPU/CSI/DDR/M4 controls, and `RESET_NUM`. Dependencies: none. Integration: DTS reset consumers use these values through the SRC provider, with drivers gating support by variant. Risks/study: inline comments explicitly mark which IDs are unsupported on related SoCs; do not assume the full namespace exists everywhere.

## `sources/bpf-next/include/dt-bindings/reset/k210-rst.h`
Purpose: Kendryte K210 SYSCTL soft-reset bit indices. Important symbols: ROM/DMA/AI/DVP/FFT/GPIO/SPI/I2S/I2C/UART/AES/FPIOA/timer/WDT/SHA/RTC. Dependencies: none. Integration: DTS reset consumers or drivers use these bit positions against `K210_SYSCTL_SOFT_RESET`. Risks/study: comment says values were taken from the vendor SDK, which is the provenance of the ABI.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-infracfg.h`
Purpose: MT6735 INFRACFG reset IDs. Important symbols: EMI/DRAMC/APXGPT/SCPSYS/PMIC/CLDMA/USBSIF/TRNG/GCE/M4U/CCIF resets. Dependencies: none. Integration: DTS reset-controller consumers use these values for the infracfg provider. Risks/study: names include both AO and PD variants, so block scope matters.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-mfgcfg.h`
Purpose: MT6735 MFGCFG reset IDs. Important symbols: `AXI` and `G3D`. Dependencies: none. Integration: DTS uses these for the GPU/mfg reset controller. Risks/study: tiny subsystem-local namespace.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-pericfg.h`
Purpose: MT6735 PERICFG reset IDs. Important symbols: UARTs, BTIF, PWM, AUXADC, DMA, IR, thermal, MSDC, I2C, USB, and `SPI0`. Dependencies: none. Integration: DTS reset consumers use these with the peripheral reset provider. Risks/study: numbering crosses from `RST0` into `RST1`, but remains flattened.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-vdecsys.h`
Purpose: MT6735 VDECSYS reset IDs. Important symbols: `VDEC` and `SMI_LARB1`. Dependencies: none. Integration: DTS reset references target these video-decoder-local reset lines. Risks/study: small local namespace.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-wdt.h`
Purpose: MT6735 TOPRGU reset IDs. Important symbols: MM, MFG, VENC, VDEC, IMG, MD, CONN, C2K resets, and `RST_NUM`. Dependencies: none. Integration: DTS/drivers can request top reset-generator software resets using these IDs. Risks/study: `RST_NUM` is count-like, while IDs themselves are sparse and not zero-based for all blocks.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6795-resets.h`
Purpose: MT6795 reset IDs across INFRACFG, MMSYS, PERICFG, and TOPRGU. Important symbols: subsystem-specific reset enums grouped by controller, including `SW_RST_NUM`. Dependencies: none. Integration: DTS must use the correct provider/controller with the matching sub-namespace. Risks/study: multiple namespaces restart at zero inside one header.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt7988-resets.h`
Purpose: MT7988 reset IDs for ETHWARP and INFRA providers. Important symbols: `MT7988_ETHWARP_RST_SWITCH`, `MT7988_INFRA_RST0_PEXTP_MAC_SWRST`, `MT7988_INFRA_RST1_THERM_CTRL_SWRST`. Dependencies: none. Integration: DTS uses these values against the correct reset provider instance. Risks/study: tiny but multi-provider header.

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt8196-resets.h`
Purpose: MT8196 reset IDs for PCIe external PHY blocks and UFS. Important symbols: `PEXTP0`, `PEXTP1`, and `UFSAO` reset lines. Dependencies: none. Integration: DTS reset consumers use controller-local IDs on those dedicated providers. Risks/study: multiple namespaces restart at zero, so provider scoping is mandatory.

## `sources/bpf-next/include/dt-bindings/reset/mt2701-resets.h`
Purpose: MT2701 reset IDs across INFRACFG, PERICFG, TOPRGU, HIFSYS, ETHSYS, and G3DSYS. Important symbols: grouped subsystem reset enums for each controller. Dependencies: none. Integration: DTS reset references must match the provider block to the right sub-namespace. Risks/study: very common MediaTek pattern of many local reset domains in one header.

## `sources/bpf-next/include/dt-bindings/reset/mt2712-resets.h`
Purpose: MT2712 TOPRGU software reset IDs. Important symbols: infra, MM, MFG, VENC, VDEC, IMG, USB, APMIXED plus `SW_RST_NUM`. Dependencies: none. Integration: DTS/drivers use these values with the top reset generator. Risks/study: single namespace, small and count-terminated.

## `sources/bpf-next/include/dt-bindings/reset/mt7621-reset.h`
Purpose: MT7621 reset IDs. Important symbols: system, DMA/FE, SPDIF, timers, GPIO, NAND, I2C/I2S/SPI/UART, Ethernet, PCIe, crypto, SDXC, PPE. Dependencies: none. Integration: DTS reset-controller consumers use these bit IDs. Risks/study: sparse numbering reflects hardware bit positions.

## `sources/bpf-next/include/dt-bindings/reset/mt7622-reset.h`
Purpose: MT7622 reset IDs across INFRACFG, PERICFG, TOPRGU, PCIe/SATA, SSUSB, and ETHSYS. Important symbols: grouped subsystem reset enums for multiple providers. Dependencies: none. Integration: DTS uses these IDs with the specific reset controller block serving each subsystem. Risks/study: many namespaces in one header; same numeric ID can mean different things under different providers.
