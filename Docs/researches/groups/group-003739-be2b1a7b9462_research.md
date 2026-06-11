## `sources/bpf-next/include/dt-bindings/reset/sun8i-v3s-ccu.h`
DT reset-binding ABI for Allwinner V3s CCU. It defines sparse numeric reset IDs (`RST_USB_PHY0`, `RST_MBUS`, `RST_BUS_*`) used by DT consumers and the CCU/reset driver; the explicit “not available on V3s” note for `RST_BUS_I2S0` matters because these numbers are stable ABI and must not be renumbered. Risk/study note: the trailing include-guard comment names `SUN8I_H3_H_`, which looks like copy/paste noise but not a functional problem.

## `sources/bpf-next/include/dt-bindings/reset/sun9i-a80-ccu.h`
Allwinner A80 CCU reset ID table for bus/peripheral resets. Important symbols are the linear `RST_BUS_*` assignments covering storage, display, audio, I2C, and UART blocks; it is self-contained and intended for DT nodes that reference reset lines by index. Main risk is ABI drift: the numbering is dense and platform-specific, so any reordering would break existing DTS users.

## `sources/bpf-next/include/dt-bindings/reset/sun9i-a80-de.h`
Reset IDs for the A80 display engine sub-block, separating front-end (`RST_FE*`), back-end (`RST_BE*`), DRC, DEU, and merge resets. It is a narrow DT ABI header likely paired with a DE reset controller, and the small contiguous numbering suggests direct register-bit mapping. Study note: distinguish these DE-local resets from the broader CCU resets in `sun9i-a80-ccu.h`.

## `sources/bpf-next/include/dt-bindings/reset/sun9i-a80-usb.h`
A80 USB reset-binding header defining host-controller and PHY/HSIC reset IDs (`RST_USB*_HCI`, `RST_USB*_PHY`, `RST_USB*_HSIC`). It is self-contained and clearly partitions controller resets from PHY-side resets, which is important for USB driver integration. Risk is misbinding HCI vs PHY lines in DTS, since the numbering is compact but semantically split.

## `sources/bpf-next/include/dt-bindings/reset/suniv-ccu-f1c100s.h`
Reset IDs for the Allwinner F1C100S CCU. The header enumerates bus and functional resets for USB, storage, media, display, codec, IR, RSB, I2C, and UART, and is consumed as DT ABI rather than implementation logic. Study note: this SoC mixes older multimedia blocks (`DE_BE`, `DE_FE`, `DEINTERLACE`, `TVE`) into one flat reset namespace.

## `sources/bpf-next/include/dt-bindings/reset/sunplus,sp7021-reset.h`
Large flat reset namespace for Sunplus SP7021. Important symbols are the many `RST_*` indices spanning system fabric, DDR, serial/IP blocks, display, security, and networking; this is purely binding ABI, but the breadth implies a matching reset controller with many domains. Risk/study note: names like `RST_PERI0/1`, `RST_RBUS_L00`, and `RST_AXI_GLOBAL` are SoC-internal and require cross-checking against hardware docs when mapping DTS usage.

## `sources/bpf-next/include/dt-bindings/reset/tegra124-car.h`
Tiny Tegra124 CAR reset binding exposing a computed namespace via `TEGRA124_RESET(x)`. Only `TEGRA124_RST_DFLL_DVCO` is defined here, meaning the binding piggybacks on a shared CAR numbering scheme where this block lives at bank `6 * 32`. Risk: consumers must preserve the arithmetic form because the encoded value is part of the binding ABI.

## `sources/bpf-next/include/dt-bindings/reset/tegra186-reset.h`
Large Tegra186 reset ID catalog for BPMP/firmware-controlled resets. The header defines a flat, firmware-facing ID space (`TEGRA186_RESET_*`) including engines, buses, display subunits, AON/BPMP/SCE domains, UFS, UPHY lanes, and a terminal `TEGRA186_RESET_SIZE`; it is central DT/firmware ABI for reset requests. Risks are high: packed numbering, reserved semantic groupings, and comments like `UFSHC_LP_SEQ` indicate IDs with behavior beyond simple bit toggles.

## `sources/bpf-next/include/dt-bindings/reset/tegra194-reset.h`
Tegra194 reset identifier table, similar in role to Tegra186 but updated for T194 blocks such as DLA, PVA, CVNAS, more PCIe/UPHY lanes, and multiple reserved holes (`RSVD_*`). Dependencies are only preprocessor-level, but integration is with firmware/BPMP reset APIs and DTS. Study note: the non-contiguous numbering and reserved IDs strongly suggest externally fixed ABI, not a source-generated enum.

## `sources/bpf-next/include/dt-bindings/reset/tegra210-car.h`
Minimal Tegra210 CAR reset binding using `TEGRA210_RESET(x)` to encode a reset-bank offset. Exposes `TEGRA210_RST_DFLL_DVCO` and `TEGRA210_RST_ADSP`, so this file is a narrow extension to a larger CAR reset space. Risk is low, but the arithmetic macro is part of the stable value definition.

## `sources/bpf-next/include/dt-bindings/reset/tegra234-reset.h`
Tegra234/Orin reset IDs for firmware-controlled reset operations. It documents the namespace more explicitly (`@defgroup bpmp_reset_ids`) and defines many subsystem, PCIe, Ethernet (`MGBE*`), UPHY, display, audio, and security resets with unsigned constants; integration is with BPMP-facing DT/reset APIs. Risks/study notes: IDs are sparse with reserved slots, lane-level resets have fine granularity, and comments imply some are sequence controls rather than simple leaf resets.

## `sources/bpf-next/include/dt-bindings/reset/thead,th1520-reset.h`
TH1520 reset-binding header split by subsystem: AO, AP, DSP, MISC, VI, VO, and VP. Each block restarts numbering from zero, so the real reset-controller context must determine which namespace applies; the symbols encode both bus-side (`*_APB`, `*_AXI`) and core-side resets. Primary risk is namespace confusion: identical numeric ranges exist in multiple subsystem sections, so DTS/users must bind against the correct controller instance.

## `sources/bpf-next/include/dt-bindings/reset/ti-syscon.h`
Flag definitions for TI syscon-based reset controllers rather than per-reset IDs. Important symbols encode capability and polarity (`ASSERT_NONE`, `DEASSERT_SET`, `STATUS_CLEAR`), letting drivers describe whether assert/deassert/status semantics are implemented and whether they are active-high vs active-low. Study note: these are bit flags for reset metadata, not reset line numbers.

## `sources/bpf-next/include/dt-bindings/reset/toshiba,tmpv770x.h`
TMPV770x reset IDs for Ethernet clocks, PCIe, SPI/UART/I2C peripherals, audio, and VIIFBS imaging blocks. It is a compact DT binding header with a linear integer namespace likely matching controller register positions. Risk/study note: some names are clock-domain-specific (`PIETHER_2P5M`, `PIETHER_125M`) rather than whole-IP resets, so DTS consumers need hardware-level mapping care.

## `sources/bpf-next/include/dt-bindings/reset/xlnx-versal-resets.h`
Versal reset IDs encoded as opaque 32-bit values, not simple small integers. The value shape (`0xc...U`) suggests bitfield-packed reset metadata consumed by Xilinx firmware/PM APIs; symbols cover PMC/PS/PL reset hierarchy, debug, CPM, PCIe, and AIE. Risk is high for manual edits because these constants likely embed multiple semantics, so they should be treated as firmware ABI tokens, not renumberable enums.

## `sources/bpf-next/include/dt-bindings/reset/xlnx-zynqmp-resets.h`
ZynqMP reset ID list used by firmware-mediated reset control. It assigns dense small integers for PCIe, CPU power/reset sequencing, peripheral buses, USB reset flavors, PLLs, PL GPO resets, and PS/PL aggregate resets. Study note: `*_PWRON` and `*_PL*` entries indicate this namespace mixes power-sequencing-style controls with classic peripheral resets.

## `sources/bpf-next/include/dt-bindings/soc/bcm-pmb.h`
Broadcom PMB block identifiers for a small set of units (`PCIE*`, `HOST_USB`, `SATA`). Purpose is SoC binding-level identification of PMB-managed blocks, probably for power/clock management code. Risk is low; the main study point is that these are block IDs, not reset or power-domain indices in the generic framework sense.

## `sources/bpf-next/include/dt-bindings/soc/bcm2835-pm.h`
BCM2835 power-domain and reset ID binding header. It defines domain indices (`BCM2835_POWER_DOMAIN_*`, plus `COUNT`) and a separate small reset namespace (`BCM2835_RESET_*`); integration is with the BCM2835 PM driver and DTS references. Risk/study note: two different resource spaces live in one file, so consumers must not mix domain IDs with reset IDs.

## `sources/bpf-next/include/dt-bindings/soc/bcm6318-pm.h`
BCM6318 power-domain ID table for PCIe, USB, EPHYs, regulators, and pad domains. It is pure binding ABI with no helper macros or dependencies. Study note: domains include board-power rails (`LDO2P5`, `SW1P0`, `PAD`), so this namespace is broader than just IP blocks.

## `sources/bpf-next/include/dt-bindings/soc/bcm63268-pm.h`
BCM63268 power-domain IDs spanning network, DSL, MIPS/FAP, USB, PCM, and WLAN pad domains. The header is a stable DT contract for PM driver lookup by integer ID. Risk is mostly semantic: similarly named BMIPS PM headers are per-SoC and not interchangeable.

## `sources/bpf-next/include/dt-bindings/soc/bcm6328-pm.h`
BCM6328 power-domain IDs for ADSL2 components, SAR, PCM, USB, PCIe, switch, and EPHY. This is another simple binding ABI header with a flat numeric space. Study note: the SoC-specific split of ADSL into MIPS/PHY/AFE is useful when reading DTS power dependencies.

## `sources/bpf-next/include/dt-bindings/soc/bcm6362-pm.h`
BCM6362 power-domain IDs, closely paralleling BCM63268 but with `ADSL_PHY` and `GMII_PADS`. Role is again DT ABI for the BMIPS PM driver. Risk is accidental reuse of IDs across SoCs; values are only meaningful within the matching controller.

## `sources/bpf-next/include/dt-bindings/soc/cpm1-fsl,tsa.h`
Freescale CPM1 TSA slot identifiers. It defines endpoint IDs for SCC/SMC channels plus `FSL_CPM_TSA_NU` as a pseudo-cell for “not used,” which is explicitly documented. Study note: this is binding vocabulary for timeslot assignment, not a runtime enum with validation logic.

## `sources/bpf-next/include/dt-bindings/soc/qcom,apr.h`
Qualcomm APR domain and ADSP service ID definitions. Important symbols are `APR_DOMAIN_*` and `APR_SVC_*`, which map DT or driver configuration onto APR routing/service selection in audio/remoteproc-style subsystems. Risk/study note: `MAX` constants are upper bounds, not valid service/domain instances.

## `sources/bpf-next/include/dt-bindings/soc/qcom,gpr.h`
Qualcomm GPR binding constants for domain IDs and a few static service/module IIDs (`APM`, `PRM`, `AMDB`, `VCPM`). It is self-contained and likely shared by audio or DSP messaging clients. Study note: unlike APR, this file is intentionally small and module-focused.

## `sources/bpf-next/include/dt-bindings/soc/qcom,gsbi.h`
Qualcomm GSBI binding definitions for protocol mode selection and CRCI selection. `GSBI_PROT_*` chooses multiplexed serial protocol behavior, while `GSBI_CRCI_*` identifies DMA request lines. Risk is semantic misconfiguration: the same GSBI block can act as I2C/SPI/UART/UIM, so this file encodes hardware mux mode, not just labels.

## `sources/bpf-next/include/dt-bindings/soc/qcom,rpmh-rsc.h`
Minimal RPMh RSC binding header defining TCS types (`SLEEP`, `WAKE`, `ACTIVE`, `CONTROL`). It is intended for DT consumers or driver tables that distinguish TCS roles in RPMh sequencing. Study note: these are role codes, not counts or bitmasks.

## `sources/bpf-next/include/dt-bindings/soc/qe-fsl,tsa.h`
Freescale QE TSA endpoint IDs for UCC channels plus `FSL_QE_TSA_NU`. It mirrors the CPM1 TSA header but targets QE hardware. Risk is low; the key study point is that CPM and QE TSA namespaces are separate despite similar semantics.

## `sources/bpf-next/include/dt-bindings/soc/rockchip,boot-mode.h`
Rockchip reboot/boot-mode magic values. `REBOOT_FLAG` occupies the high 24 bits, and boot modes add low-byte selectors (`BOOT_NORMAL`, `BOOT_BL_DOWNLOAD`, `BOOT_RECOVERY`, `BOOT_FASTBOOT`); these values likely cross firmware/kernel boundaries. Risk: the encoded magic is ABI, so deriving new values must preserve the tag scheme.

## `sources/bpf-next/include/dt-bindings/soc/rockchip,vop2.h`
Endpoint IDs for Rockchip VOP2 display routing (`RGB0`, `HDMI*`, `EDP*`, `MIPI*`, `LVDS*`, `DP*`). Purpose is DT-side identification of output endpoints in display graph descriptions. Study note: numbering starts at 1, so zero is probably reserved/invalid by convention.

## `sources/bpf-next/include/dt-bindings/soc/samsung,boot-mode.h`
Samsung Exynos Auto v9 boot-mode values for fastboot, bootloader, and recovery. It is a tiny DT binding header carrying raw mode bytes rather than bitfields. Risk is low, but the values likely need exact firmware agreement.

## `sources/bpf-next/include/dt-bindings/soc/samsung,exynos-usi.h`
Samsung Exynos USI mode codes. Important symbols select UART/SPI/I2C multiplexing (`USI_MODE_*`) and provide deprecated aliases (`USI_V2_*`) for compatibility, showing active ABI migration without breaking old DTS. Study note: deprecated aliases should not be removed casually because DTS source may still reference them.

## `sources/bpf-next/include/dt-bindings/soc/tegra-pmc.h`
Tegra PMC clock-output IDs for `CLK_OUT_1..3` and `CLK_BLINK`, plus `CLK_MAX`. This is a small binding header for PMC-driven exported clocks. Risk/study note: `CLK_MAX` is a count sentinel, not a clock ID to request.

## `sources/bpf-next/include/dt-bindings/soc/ti,sci_pm_domain.h`
TI SCI power-domain share-mode constants: `TI_SCI_PD_EXCLUSIVE` and `TI_SCI_PD_SHARED`. The file encodes policy/ownership semantics for PM domain requests, not domain identities. Study note: the convention uses `1` for exclusive and `0` for shared, which is easy to invert if treated as a boolean “shared” flag.

## `sources/bpf-next/include/dt-bindings/sound/adi,adau1977.h`
Binding constants for ADAU1977 microphone bias voltage selection. Symbols map DT values to register encodings from 5.0V through 9.0V. Risk is low; the study point is that these are raw selector codes, not millivolt values.

## `sources/bpf-next/include/dt-bindings/sound/apq8016-lpass.h`
Compatibility wrapper for APQ8016 LPASS bindings that simply includes `qcom,lpass.h`. Its purpose is source compatibility while centralizing AIF IDs in the common Qualcomm header. Study note: there is no local namespace here, so changes belong in the shared include.

## `sources/bpf-next/include/dt-bindings/sound/audio-graph.h`
Audio-graph trigger-order constants for DPCM/graph binding properties (`SND_SOC_TRIGGER_LINK`, `COMPONENT`, `DAI`, `SIZE`). This file documents default ordering in comments and provides stable small enums for DT properties such as `link-trigger-order`. Risk: `SND_SOC_TRIGGER_SIZE` is explicitly “should be last,” so reordering breaks parser assumptions.

## `sources/bpf-next/include/dt-bindings/sound/cs35l32.h`
CS35L32 binding values for boost manager mode, data formatting, battery threshold, and battery recovery settings. It is a compact codec-configuration vocabulary used by DT parsing in the driver. Study note: paired threshold/recovery enums are separate namespaces even when numeric ranges overlap.

## `sources/bpf-next/include/dt-bindings/sound/cs35l45.h`
CS35L45 DT binding support focused on ASP TX Hi-Z control and GPIO subnode semantics. Only a few constants are needed (`CS35L45_ASP_TX_HIZ_*`, `CS35L45_NUM_GPIOS`), while extensive comments define valid property meanings for each GPIO pin role; this header therefore acts partly as executable documentation. Risk/study note: most of the ABI is comment-described property encoding rather than macro-heavy, so downstream parsing must match the documented numeric meanings exactly.

## `sources/bpf-next/include/dt-bindings/sound/cs42l42.h`
CS42L42 binding constants for headset/jack detection tuning: HPOUT load/clamp, tip-sense inversion/debounce, button debounce bounds/defaults, headset detect levels, and HS bias ramp rates/times. Integration is with DT-configurable analog front-end behavior in the codec driver. Risk is semantic, not structural: some macros are defaults/min/max rather than enum selectors.

## `sources/bpf-next/include/dt-bindings/sound/cs48l32.h`
CS48L32 DSP binding constants for analog input type (`DIFF`/`SE`) and PDM supply source (`VOUT_MIC`/`MICBIAS1`). It is small but ABI-relevant for codec/DSP node properties. Study note: the copyright year range reaching 2025 suggests active maintenance despite the tiny surface.

## `sources/bpf-next/include/dt-bindings/sound/fsl-imx-audmux.h`
Rich i.MX AUDMUX binding header defining port IDs and register-field helper macros for multiple hardware generations. Important symbols are port selectors (`MX27_*`, `MX31_*`, `MX51_*`) and bitfield constructors like `IMX_AUDMUX_V1_PCR_*` / `V2_PTCR_*` / `V2_PDCR_*`, which drivers or board code can use to build register values. Risk: V1 and V2 helpers target different IP layouts, so mixing them would silently program wrong bits.

## `sources/bpf-next/include/dt-bindings/sound/madera.h`
Madera codec binding constants for analog input mode and DMIC reference source, with CS47L35-specific aliases for bias rails. It is a shared codec-family vocabulary used by DT consumers. Study note: `CS47L35_DMIC_REF_*` intentionally overlaps the generic numbering and serves as family-specific naming, not a separate encoding.

## `sources/bpf-next/include/dt-bindings/sound/meson-aiu.h`
Amlogic AIU endpoint/control IDs. It defines sink/source identifiers (`AIU_CPU`, `AIU_HDMI`, `AIU_ACODEC`), CPU-side path IDs, and controller selectors (`CTRL_I2S`, `CTRL_PCM`, `CTRL_OUT`) used to wire audio graph components. Risk is low; values are small and clearly partitioned by function.

## `sources/bpf-next/include/dt-bindings/sound/meson-g12a-toacodec.h`
Simple route IDs for the Meson G12A `toacodec` crossbar (`IN_A/B/C`, `OUT`). Purpose is DT-level mux topology description. Study note: this file encodes port numbering only; route semantics come from the driver.

## `sources/bpf-next/include/dt-bindings/sound/meson-g12a-tohdmitx.h`
Route IDs for the Meson G12A HDMI TX audio bridge, covering I2S and SPDIF inputs/outputs. It is another tiny graph-binding header where stable small integers identify ports. Risk is mainly human: mixed I2S/SPDIF numbering in one space can be misread without the names.

## `sources/bpf-next/include/dt-bindings/sound/microchip,pdmc.h`
Microchip PDMC binding constants for data pin placement (`DS0/DS1`) and clock-edge sampling polarity. The file is small and self-contained, intended for digital mic interface configuration in DT. Study note: values are raw selector codes, not booleans with generic meanings.

## `sources/bpf-next/include/dt-bindings/sound/qcom,lpass.h`
Core Qualcomm LPASS AIF/DMA/MCLK binding header. It defines MI2S interface IDs, DisplayPort RX, many codec DMA endpoints, voice-assistant DMA endpoints, and one MCLK ID, serving as a common namespace shared by SoC-specific wrappers. Risk/study note: the header mixes stream endpoint IDs and clock IDs, so consumers must use the right subset for each property.

## `sources/bpf-next/include/dt-bindings/sound/qcom,q6afe.h`
Backward-compatibility wrapper that includes `qcom,q6dsp-lpass-ports.h` and explicitly warns not to delete it. Its only integration role is preserving old include paths while moving the canonical definitions elsewhere. Study note: compatibility stubs like this are part of source ABI even when functionally empty.

## `sources/bpf-next/include/dt-bindings/sound/qcom,q6asm.h`
Qualcomm Q6ASM binding constants for multimedia frontend DAI indices (`MULTIMEDIA1..16`) and DAI direction (`TX_RX`, `TX`, `RX`). It is a narrow, driver-facing namespace for audio session setup. Risk is low, but the numeric ordering of frontend DAIs is externally visible and should remain stable.

## `sources/bpf-next/include/dt-bindings/sound/qcom,q6dsp-lpass-ports.h`
Large Qualcomm audio port/clock binding header. It defines LPASS virtual port IDs across HDMI/DisplayPort, Slimbus, MI2S, many TDM lanes, USB, codec DMA, LPI MI2S, plus a large clock-ID namespace and clock-attribute constants; this is central ABI for Qualcomm audio DSP and LPASS graphing. Risks: extremely broad flat namespaces, aliasing like `DISPLAY_PORT_RX_0`, and distinct subspaces (ports, clocks, attributes) in one file make misuse easy.

## `sources/bpf-next/include/dt-bindings/sound/qcom,wcd9335.h`
WCD9335 audio interface IDs (`AIF1..AIF4`, playback/capture variants). Purpose is compact DT/driver enumeration of codec data interfaces. Study note: this namespace is codec-specific and not shared with WCD934x despite similar names.

## `sources/bpf-next/include/dt-bindings/sound/qcom,wcd934x.h`
WCD934x audio interface IDs, extending the WCD9335-style set with `AIF4_VIFEED` and `AIF4_MAD_TX`. Integration role is the same: DT/driver interface selection for codec data paths. Risk is mild compatibility confusion because the macro names overlap conceptually but not completely with WCD9335.

## `sources/bpf-next/include/dt-bindings/sound/rt5640.h`
RT5640 binding constants for DMIC pin routing, jack-detect source selection, and over-current detect scale factor. This is codec DT vocabulary used to translate platform wiring into register programming. Study note: DMIC1 and DMIC2 pin enums are separate namespaces even though both start at zero.

## `sources/bpf-next/include/dt-bindings/sound/rt5651.h`
RT5651 binding constants for jack-detect source and over-current detect scaling. It is a trimmed-down counterpart to `rt5640.h` for a related codec family. Risk is low; the key difference is the smaller JD namespace.

## `sources/bpf-next/include/dt-bindings/sound/samsung-i2s.h`
Samsung I2S clock index binding header. `CLK_I2S_CDCLK`, `CLK_I2S_RCLK_SRC`, and `CLK_I2S_RCLK_PSR` identify gate/mux/divider clocks exported by the I2S block. Study note: comments map these IDs to specific register concepts (`IISMOD`, `IISPSR`), which is useful when tracing driver clock lookups.

## `sources/bpf-next/include/dt-bindings/sound/sc7180-lpass.h`
Another Qualcomm LPASS compatibility wrapper, this time for SC7180, that only includes `qcom,lpass.h`. Its role is source-level include stability for SoC-specific code. Risk/study note: the closing comment still says `__DT_APQ8016_LPASS_H`, indicating copy-paste drift but no ABI issue.

## `sources/bpf-next/include/dt-bindings/sound/tas2552.h`
TAS2552 binding macros for PLL/PDM clock source selection. It defines a compact encoding where bit 0 selects target (`PLL_CLKIN` vs `PDM_CLK`) and higher bits choose the actual source (`MCLK`, `BCLK`, `IVCLKIN`, fixed 1.8); helper macros compose the final selector values. Study note: this is bitfield construction, not plain enum values, so decoding requires the mask and source macros together.

## `sources/bpf-next/include/dt-bindings/sound/tlv320adc3xxx.h`
TLV320ADC3xxx binding constants for GPIO function selection and MICBIAS voltage selection. It documents reserved value holes in the GPIO selector space, which is important for parser validation. Risk/study note: comments, not type safety, distinguish true GPIO modes from codec-clock/interrupt alternate functions.

## `sources/bpf-next/include/dt-bindings/sound/tlv320aic31xx.h`
TLV320AIC31xx binding constants for MICBIAS voltage and PLL input source. This is a simple codec DT vocabulary header with raw register-like selector codes. Risk is low, but `MICBIAS_*` starts at `1`, so zero may mean unspecified/disabled outside this file.

## `sources/bpf-next/include/dt-bindings/spmi/spmi.h`
SPMI addressing-mode constants: `SPMI_USID` and `SPMI_GSID`. It is a minimal binding header for SPMI device identification style. Study note: values are selector types, not bus addresses themselves.

## `sources/bpf-next/include/dt-bindings/thermal/lm90.h`
LM90 thermal binding constants naming local, remote, and second remote temperature channels. Purpose is to identify sensor inputs in DT or driver configuration. Risk is negligible; it is a tiny stable enum.

## `sources/bpf-next/include/dt-bindings/thermal/mediatek,lvts-thermal.h`
Large MediaTek LVTS thermal binding header enumerating thermal sensor indices per SoC family (`MT7987`, `MT7988`, `MT8186`, `MT8188`, `MT8195`, `MT8192`, `MT8196`). Integration is with LVTS thermal-zone/channel mapping in DTS and drivers. Main study note: each SoC block restarts numbering from zero, so IDs are controller-family-local rather than globally comparable.

## `sources/bpf-next/include/dt-bindings/thermal/tegra114-soctherm.h`
Tegra114 SoCTherm binding values for sensor selection (`CPU`, `MEM`, `GPU`, `PLLX`) and throttling levels (`NONE`..`HIGH`). It is a compact DT ABI for thermal-zone and throttle configuration. Risk is low; the split between sensor IDs and throttle levels is clean.

## `sources/bpf-next/include/dt-bindings/thermal/tegra124-soctherm.h`
Tegra124 SoCTherm binding constants, similar to Tegra114 but adding `SENSOR_NUM` and using generic `TEGRA_SOCTHERM_THROT_LEVEL_*` names. This suggests some shared driver parsing across Tegra generations. Study note: sensor namespace is SoC-local, while throttle-level namespace is shared-style.

## `sources/bpf-next/include/dt-bindings/thermal/tegra186-bpmp-thermal.h`
Tegra186 BPMP thermal-zone IDs (`CPU`, `GPU`, `AUX`, `PLLX`, `AO`). The file is minimal and firmware-facing: DTS or drivers identify BPMP-managed thermal zones by these integers. Risk is low, but note numbering starts at `2`, implying reserved/hidden zones below.

## `sources/bpf-next/include/dt-bindings/thermal/tegra194-bpmp-thermal.h`
Tegra194 BPMP thermal-zone IDs, extending the Tegra186-style set with `TJ_MAX`. Same role and same caveat: these are firmware ABI indices, not arbitrary enums. Study note: numbering again starts at `2`, so consumers should not infer zero-based arrays without checking the driver.

## `sources/bpf-next/include/dt-bindings/thermal/tegra234-bpmp-thermal.h`
Tegra234 BPMP thermal-zone IDs for CPU, GPU, CV engines, multiple SOC sensors, and `TJ_MAX`. Unlike Tegra186/194, this namespace starts at `0`, so generation-specific assumptions matter. Risk is compatibility: do not reuse earlier Tegra zone tables for Orin.

## `sources/bpf-next/include/dt-bindings/thermal/thermal.h`
Generic thermal binding helper defining `THERMAL_NO_LIMIT` as `~0`. It is used as a sentinel for “unbounded” cooling-device limits in DT or thermal framework code. Risk/study note: the macro is intentionally typeless and will rely on the consumer’s integer width.

## `sources/bpf-next/include/dt-bindings/thermal/thermal_exynos.h`
Samsung Exynos TMU trimming-type constants (`TYPE_ONE_POINT_TRIMMING*`, `TYPE_TWO_POINT_TRIMMING`, `TYPE_NONE`). Purpose is DT-side encoding of calibration data interpretation for thermal monitoring units. Study note: names imply hardware-fuse policy rather than runtime thermal states.

## `sources/bpf-next/include/dt-bindings/usb/pd.h`
Comprehensive USB Power Delivery binding/encoding header. It defines PDO/APDO types, bit positions, constructor macros (`PDO_FIXED`, `PDO_BATT`, `PDO_VAR`, `PDO_PPS_APDO`, `PDO_SPR_AVS_SNK_APDO`), fast-role-swap values, and extensive VDO constructors for identity/cable/AMA/VPD metadata; this is effectively protocol encoding infrastructure shared by DT and drivers. Risks are substantial: units vary per field (50mV, 10mA, 250mW, 100mV, etc.), many macros encode raw spec bitfields, and malformed inputs can silently truncate through masks.

## `sources/bpf-next/include/dt-bindings/watchdog/aspeed-wdt.h`
Aspeed watchdog reset-mask definitions for AST2500/2600/2700, including per-bank default masks. It provides bit positions for reset targets across multiple SoC generations, so DT or drivers can describe which subsystems a watchdog timeout should reset. Risk/study note: this is a bitmask ABI, not enumerated IDs, and the presence of multiple banks/defaults means generation-specific interpretation is mandatory.

## `sources/bpf-next/include/hyperv/hvgdk.h`
Higher-level Hyper-V guest development kit header. It includes `hvgdk_mini.h` and `hvgdk_ext.h`, defines Linux guest ID vendor info, very large packed ABI structs for enlightened VMCS/VMCB state, assist-page data, connection IDs, and GPA-unmap input, and exposes clean-field and synthetic-exit constants. Risks are high: packed layout and bitfields must match the Hyper-V TLFS exactly, and any field drift would break nested virtualization or hypercall ABI.

## `sources/bpf-next/include/hyperv/hvgdk_ext.h`
Hyper-V extended guest hypercall additions layered on `hvgdk_mini.h`. Important pieces are extended hypercall IDs (`QUERY_CAPABILITIES`, `MEMORY_HEAT_HINT`), capability flags, heat-hint enums, the page-size-derived `HV_MEMORY_HINT_MAX_GPA_PAGE_RANGES`, and the packed `hv_memory_hint` payload using `union hv_gpa_page_range`. Study note: the page-fit macro hard-codes hypercall buffer budgeting, so any struct-size change is ABI-sensitive.

## `sources/bpf-next/include/hyperv/hvgdk_mini.h`
Foundational Hyper-V guest ABI header. It brings in `linux/types.h` and `linux/bits.h`, defines status codes, page constants, x86/arm64 MSR/register namespaces, feature bits, hypercall codes and encoding masks, SynIC/timer/message formats, register names/values, GPA range formats, interrupt/MSI/MMIO/intercept structs, and many architecture-conditional unions. This file is the core dependency for the other Hyper-V headers; its main risks are exact packed-layout requirements, conditional ABI differences between x86 and arm64, and comments that tie constants to external TLFS behavior.

## `sources/bpf-next/include/hyperv/hvhdk.h`
Higher-level Hyper-V host/root-partition development kit header built on `hvhdk_mini.h` and `hvgdk.h`. It defines stats pages, VP register pages, partition-creation properties, synthetic processor feature exposure, port/connection/SynIC state, VP state mapping/get-set APIs, intercept message formats, scheduler messages, dispatch-VP input/output, and sparse SPA host-access operations. Risks/study notes: many structs are hypercall payloads or mapped shared-memory pages with exact packing/alignment requirements, and several static assertions/size couplings show that layout is critical.

## `sources/bpf-next/include/hyperv/hvhdk_mini.h`
Compact Hyper-V host/root ABI building blocks. It defines generic-set formats, scheduler/system/property enums, partition property codes/capability structs, GPA mapping/access structures, sleep/crashdump/system-property payloads, port/device/interrupt structures, and PCI/device identity encodings used by root-partition hypercalls. Study note: this file is more management/control-plane oriented than `hvgdk_mini.h`, but it is equally ABI-sensitive because many unions encode TLFS wire formats.

## `sources/bpf-next/include/keys/asymmetric-parser.h`
Registration interface for asymmetric key parsers in the Linux key subsystem. `struct asymmetric_key_parser` holds linkage, module ownership, name, and a `parse()` callback expected to return `EBADMSG` for unrecognized blobs; helper APIs register/unregister parsers. Integration role is key instantiation-time format probing, and the main study point is the parser contract around `struct key_preparsed_payload`.

## `sources/bpf-next/include/keys/asymmetric-subtype.h`
Subtype interface for asymmetric keys. `struct asymmetric_key_subtype` binds describe/destroy/query/EDS/verify operations to a subtype name, and the inline `asymmetric_key_subtype()` accessor retrieves the subtype pointer from `key->payload.data[asym_subtype]`. Risk/study note: payload slot conventions are defined elsewhere and must stay consistent with `asymmetric-type.h`.

## `sources/bpf-next/include/keys/asymmetric-type.h`
Core asymmetric-key type definitions. It declares `key_type_asymmetric`, fixes payload-slot meanings through `enum asymmetric_payload_bits`, defines binary key-ID containers (`asymmetric_key_id`, `asymmetric_key_ids`), exposes lookup/comparison/generation helpers, and provides inline accessors for key IDs and public keys. Risks: these payload-slot indices are effectively ABI within the key subsystem, and `struct asymmetric_key_id` uses flexible array sizing with `__counted_by(len)`.

## `sources/bpf-next/include/keys/big_key-type.h`
Public declarations for the “big_key” key type. It exports `key_type_big_key` plus preparse/free/revoke/destroy/describe/read/update hooks, showing that implementation is elsewhere but this header is the internal interface for the key subsystem. Study note: the design splits lifecycle operations cleanly, which is useful when tracing key-type registration.

## `sources/bpf-next/include/keys/ceph-type.h`
Minimal declaration of the Ceph key type (`key_type_ceph`). Purpose is just to expose the type object to other kernel code. No notable risks beyond ordinary internal-header linkage.

## `sources/bpf-next/include/keys/dns_resolver-type.h`
Minimal declaration of the DNS resolver key type (`key_type_dns_resolver`). It includes `linux/key-type.h` and exposes only the type object. Study note: this is internal key-subsystem plumbing, not a parser or payload definition.

## `sources/bpf-next/include/keys/encrypted-type.h`
Payload definition and type declaration for encrypted keys. `struct encrypted_key_payload` stores format/master-description strings, IV, encrypted/decrypted buffers, several lengths, an RCU head, and trailing payload data, while `key_type_encrypted` identifies the key type. Risk/study note: many pointers reference slices of one allocated blob, so lifetime/layout discipline is central to safe use.

## `sources/bpf-next/include/keys/keyring-type.h`
Very small internal header for keyring key type support, including `linux/key.h` and `linux/assoc_array.h`. There are no declarations here beyond dependencies, so its role is mainly to centralize includes for keyring implementation code. Study note: despite the filename, no `key_type` symbol is exposed here.

## `sources/bpf-next/include/keys/request_key_auth-type.h`
Definition of the request-key authorization token payload. `struct request_key_auth` stores target/destination keys, credentials, callout data, PID, and a small operation string, and `get_request_key_auth()` fetches it from `key->payload.data[0]`. Risks: the payload is RCU-managed and `__randomize_layout`, so users must not depend on field offsets in external tooling.

## `sources/bpf-next/include/keys/rxrpc-type.h`
RxRPC key-type interface and payload definitions. It declares `key_type_rxrpc`, null-key access, RxKAD and RxGK token layouts, token list chaining, raw v1 payload structure, AFS token size limits, and time conversion helpers that clamp to protocol range. Risks/study notes: ticket/key structs use flexible arrays and protocol-sized fields, and the explicit size caps are important when auditing parser robustness.

## `sources/bpf-next/include/keys/system_keyring.h`
System-keyring control surface for trusted, secondary, machine, blacklist, revocation, and IMA blacklist keyrings. It exposes many policy helpers whose availability is conditioned on Kconfig symbols, with inline stubs/fallback aliases when disabled; it also defines `enum blacklist_hash_type`. Main risk is behavior varying sharply by build configuration, so call sites must understand the stubbed semantics (`0`, `NULL`, `-ENOKEY`, or aliasing to rejection handlers).

## `sources/bpf-next/include/keys/trusted-type.h`
Core trusted-keys definitions. It sets key/blob size limits, defines `trusted_key_payload`, option parsing state in `trusted_key_options`, the backend vtable `trusted_key_ops`, source registration structure, and a debug-only payload dump helper gated by `TRUSTED_DEBUG`. Risks: compile-time size limits vary with `CONFIG_TRUSTED_KEYS_PKWM`, and backend implementations must obey the payload/blob contract exactly.

## `sources/bpf-next/include/keys/trusted_caam.h`
Backend declaration for CAAM-based trusted keys: `trusted_key_caam_ops`. It is a tiny plug-in header whose role is to expose one `trusted_key_ops` implementation to the core trusted-key code. No extra risks beyond backend selection.

## `sources/bpf-next/include/keys/trusted_dcp.h`
Backend declaration for DCP-based trusted keys: `dcp_trusted_key_ops`. Same integration role as CAAM/TEE/TPM backend headers. Study note: the symbol name differs from the file stem (`dcp_trusted_key_ops` vs “trusted_key_dcp”), so grep patterns should account for that.

## `sources/bpf-next/include/keys/trusted_pkwm.h`
PKWM trusted-key backend header. It declares `pkwm_trusted_key_ops`, defines `struct trusted_pkwm_options` with `wrap_flags`, and provides a `dump_options()` helper that decodes secure-boot-related bits via `BIT(0)`/`BIT(1)` and `pr_debug()`. Risk/study note: the conditional logging logic treats the two secure-boot bits asymmetrically, so reading the helper is necessary to understand the policy encoding.

## `sources/bpf-next/include/keys/trusted_tee.h`
TEE backend declaration for trusted keys: `trusted_key_tee_ops`. It includes the core trusted-type definitions and exposes only the backend vtable. No notable complexity beyond modular backend wiring.

## `sources/bpf-next/include/keys/trusted_tpm.h`
TPM backend declaration plus TPM2 helper prototypes for sealing and unsealing trusted keys. It exposes `trusted_key_tpm_ops` and typed entry points taking `tpm_chip`, payload, and options structures. Study note: unlike the simpler backend headers, this one also exports explicit TPM2 operation helpers.

## `sources/bpf-next/include/keys/user-type.h`
User/logon key-type payload and lifecycle API, gated by `CONFIG_KEYS`. `struct user_key_payload` is RCU-managed, stores `datalen`, and aligns trailing data to `u64`; the header also exposes type objects, lifecycle hooks, and inline RCU/locked payload accessors. Risks: semantics rely on key-semaphore/RCU rules documented in the comments, so misuse is concurrency-sensitive.

## `sources/bpf-next/include/kunit/assert.h`
KUnit assertion data-model and formatting API. It defines assertion/expectation types, source locations, a family of concrete failed-assert payload structs (`kunit_fail_assert`, unary/binary/pointer/string/memory assertions), formatter prototypes, and a few CONFIG_KUNIT-only helpers for message printing and hexdumps. Study note: this header models failure serialization rather than the higher-level expectation macros users normally call.

## `sources/bpf-next/include/kunit/attributes.h`
KUnit attribute-filtering interface. It defines `struct kunit_attr_filter` and exposes helpers to count filters, iterate to the next parsed filter, print suite/test attributes, and return a filtered suite copy. Risk/study note: the API uses mutable string parsing (`char **filters`, in-place traversal), so callers need to manage input buffer lifetime.

## `sources/bpf-next/include/kunit/clk.h`
KUnit-managed clock helper declarations. The APIs wrap common clock acquisition/registration/provider setup (`clk_get_kunit`, `clk_prepare_enable_kunit`, `clk_hw_register_kunit`, `of_clk_add_hw_provider_kunit`) so resources are tied to test lifetime. Integration role is test scaffolding for clock consumers/providers; risk is low and mainly about requiring compatible fake device-tree/device context.

## `sources/bpf-next/include/kunit/device.h`
KUnit fake-device helper API, enabled only with `CONFIG_KUNIT`. It provides test-managed driver and device creation/registration/unregistration helpers around a KUnit bus, allowing drivers to be exercised without platform-specific scaffolding. Study note: the header’s comments are the main specification; there are no inline fallbacks here because the declarations are omitted entirely when KUnit is off.

## `sources/bpf-next/include/kunit/of.h`
KUnit helpers for device-tree object lifetime and overlay application. It conditionally provides managed wrappers for `of_node_put()` and `of_overlay_fdt_apply()`, skip-on-missing-config stubs, plus macros for built-in overlay symbol naming (`OF_OVERLAY_DECLARE`, `of_overlay_apply_kunit`). Risks: behavior depends on several Kconfig combinations, and the overlay helper assumes dtbo objects compiled with specific linker symbols.

## `sources/bpf-next/include/kunit/platform_device.h`
KUnit-managed platform-device/platform-driver helper declarations. The API covers allocation/addition of `platform_device`, probe synchronization setup, and managed driver registration, making platform-driver tests less manual. Study note: this is a pure declaration header; semantics depend on the KUnit support implementation elsewhere.


