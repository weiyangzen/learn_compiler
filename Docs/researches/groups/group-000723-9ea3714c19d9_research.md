## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx94-power.h`
- Purpose: DT binding-style header defining i.MX94 power-domain IDs and performance-domain IDs for use in DTS power/performance state references.
- Important symbols/configuration: `IMX94_PD_*` is a flat domain ID map (`ANA` through `WAKEUP`, 0..18); `IMX94_PERF_*` defines performance domains (`M33`, `M33S`, `WAKEUP`, `M70`, `M71`, `DRAM`, `HSIO`, `NPU`, `NOC`, `A55`, `DISP`).
- Dependencies/integration role: no code dependencies in-file; intended for C-preprocessed DTS includes and must stay numerically aligned with the platform power-domain/performance provider seen by firmware/kernel drivers.
- Risks/study notes: numeric values are effectively ABI; there is no count/sentinel macro, so extensions are manual; naming overlaps with i.MX95/i.MX952 but the sets differ, so cross-SoC copy/paste is risky.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-clock.h`
- Purpose: clock ID binding header for i.MX95, exposing source clocks, root clocks, and a few selector/CGC-style IDs to DTS and clock consumers.
- Important symbols/configuration: source IDs are explicitly documented to match SCMI firmware; `IMX95_CCM_NUM_CLK_SRC` is `41` and later root IDs are derived from that base; `IMX95_CLK_RESERVED*` slots preserve numbering; tail entries include selector-like IDs such as `IMX95_CLK_SEL_A55C0`..`A55C5`, `IMX95_CLK_SEL_DRAM`, and `IMX95_CLK_GPU_CGC`.
- Dependencies/integration role: depends on stable numbering shared with i.MX95 SCMI/clock firmware and the Linux clock provider/consumer model; DTS nodes can reference these IDs for clocks exported by NXP clock control.
- Risks/study notes: large flat numeric space is easy to misindex, especially where `+ 123 + n` is used; reserved holes imply ABI preservation rather than cleanup; compare carefully with `imx95-power.h` because clock and power namespaces are related conceptually but not structurally identical.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-pinfunc.h`
- Purpose: pin multiplexing binding header for i.MX95; each macro encodes one pad/function choice as a five-cell tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Important symbols/configuration: macros are grouped by pad and expose alternates for JTAG/DAP, GPIO, CAN, LPI2C/LPSPI/LPUART, FLEXIO, ENET/NETC, USDHC, XSPI/FLEXSPI, SAI/PDM, CCM clock outputs, and various mix-domain signals; `input_reg == 0x0000` usually means no daisy-chain select register.
- Dependencies/integration role: consumed by DTS pinctrl nodes that pass the tuple to the i.MX pinctrl driver; register offsets and input select values must match the SoC pinctrl hardware programming model exactly.
- Risks/study notes: this file is pure data but highly ABI-sensitive; wrong `mux_mode` or `input_val` can silently route the wrong peripheral; several signals appear on multiple pads with different daisy selections, so study both function name and input selector, not just the pad label.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-power.h`
- Purpose: i.MX95 power/performance binding header, similar to the i.MX94 file but with a larger domain set.
- Important symbols/configuration: `IMX95_PD_*` covers 23 domains including `CAMERA`, six A55 core domains plus `A55P`, and accelerator/display domains (`GPU`, `NPU`, `VPU`); `IMX95_PERF_*` adds `ELE`, `GPU`, `VPU`, `CAM`, and `DISP`.
- Dependencies/integration role: meant for DTS consumers of power domains and performance states; IDs must match the underlying firmware/kernel provider ABI.
- Risks/study notes: the presence of `IMX95_PERF_ELE` and six A55 core entries distinguishes this file from `imx94-power.h` and `imx952-power.h`; no self-describing metadata exists beyond the names, so external users must know the expected cell format.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-clock.h`
- Purpose: clock ID binding header for i.MX952 with source, root, GPR selector, and clock-gate/CGC enumerations.
- Important symbols/configuration: source clocks are `0..40` and include both `IMX952_CLK_EXT` and `IMX952_CLK_EXT1/EXT2`; root clocks continue as fixed IDs `41..170`; GPR selectors are `171..178`; CGC IDs are `179..197`; many `RESERVED*` names preserve numbering gaps.
- Dependencies/integration role: numeric IDs are intended for DTS/kernel clock consumers and must track the i.MX952 clock provider/firmware definition; unlike `imx95-clock.h`, most IDs are written as explicit literals rather than base-plus-offset macros.
- Risks/study notes: explicit numbering is clearer for review but easier to break during insertions; the file mixes logical categories in one namespace, so consumers must know whether an ID names a source, root, selector, or gate; compare carefully with i.MX95 because names are similar but numbering and inventory differ.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-pinfunc.h`
- Purpose: i.MX952 pinmux binding header defining per-pad alternate functions via the same five-cell tuple used by other NXP i.MX pinctrl headers.
- Important symbols/configuration: visible groups include `WAKEUPMIX_TOP`, `AONMIX_TOP`, `NETCMIX_TOP`, `HSIOMIX_TOP`, `AUDMIX`, `USDHC`, `XSPI1_A`, `XSPI_SLV`, `SAI`, `CAN`, `FLEXIO`, `GPIO`, and `CCMSRCGPCMIX_TOP`; compared with i.MX95, namespaces and signal labels are more mix-domain-qualified.
- Dependencies/integration role: DTS pinctrl nodes use these tuples directly; the binding depends on exact register offsets and daisy-chain input selectors understood by the i.MX952 pinctrl driver/hardware.
- Risks/study notes: like all pinfunc tables, this is easy to misuse because many pads expose the same peripheral on different alternates; the `WAKEUPMIX_TOP_*` and `XSPI_SLV_*` naming suggests integration across multiple hardware islands, so reviewing the signal’s mix domain matters, not just the peripheral name.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-power.h`
- Purpose: i.MX952 power/performance binding header for DTS power-domain and performance-state references.
- Important symbols/configuration: `IMX952_PD_*` defines 21 domains, including four A55 cores plus `A55P`, and accelerator domains `GPU`, `NPU`, `VPU`; `IMX952_PERF_*` defines 12 performance classes and does not include the `ELE` class present on i.MX95.
- Dependencies/integration role: no direct code dependency beyond DTS preprocessing; IDs must line up with the kernel/firmware power-management provider for this SoC.
- Risks/study notes: this sits between i.MX94 and i.MX95 in complexity; core-count differences and the missing `ELE` performance domain make SoC-family assumptions unsafe.

## `sources/bpf-next/arch/arm64/boot/dts/hisilicon/Makefile`
- Purpose: Kbuild manifest for HiSilicon ARM64 device trees.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_HISI)` conditionally adds seven DTBs, covering HiKey boards, Poplar, and HIP05/HIP06/HIP07 platforms.
- Dependencies/integration role: participates in the ARM64 DT build; enabling `CONFIG_ARCH_HISI` causes these `.dtb` targets to be built and packaged.
- Risks/study notes: purely declarative, but target naming is the build ABI for downstream packaging/scripts; no overlays or composite DTB rules are present here.

## `sources/bpf-next/arch/arm64/boot/dts/intel/Makefile`
- Purpose: Kbuild manifest for Intel ARM64 DTS outputs.
- Important symbols/configuration: `CONFIG_ARCH_INTEL_SOCFPGA` builds a grouped list of SoCFPGA Agilex/N5X DTBs; `CONFIG_ARCH_KEEMBAY` adds `keembay-evm.dtb`.
- Dependencies/integration role: drives which Intel DTBs are compiled when the corresponding architecture configs are enabled.
- Risks/study notes: line continuations make the SoCFPGA list easy to extend, but any rename affects build products directly; no overlay composition logic is present.

## `sources/bpf-next/arch/arm64/boot/dts/lg/Makefile`
- Purpose: minimal Kbuild manifest for LG ARM64 DTS files.
- Important symbols/configuration: `CONFIG_ARCH_LG1K` gates two reference-board DTBs, `lg1312-ref.dtb` and `lg1313-ref.dtb`.
- Dependencies/integration role: simple architecture-to-output mapping used by the DT build system.
- Risks/study notes: trivial file, but the lack of subdirs/overlays means board coverage is entirely explicit here.

## `sources/bpf-next/arch/arm64/boot/dts/marvell/Makefile`
- Purpose: Kbuild manifest for Marvell ARM64 DTS targets plus delegation into a subdirectory.
- Important symbols/configuration: `CONFIG_ARCH_MVEBU` gates a large board list spanning Armada 37xx/70xx/80xx, CN913x, AC5, and ClearFog variants; `subdir-y += mmp` descends into the Marvell MMP subtree.
- Dependencies/integration role: central build entry for Marvell DTBs; Kbuild also recurses into `marvell/mmp` regardless of the `CONFIG_ARCH_MVEBU` DTB list.
- Risks/study notes: board naming is dense and variant-heavy (`-A/-B`, `-emmc`, `-ultra`, `-singleshot`), so review diffs carefully for accidental duplication or omission; subdir recursion is easy to miss if only scanning the dtb lines.

## `sources/bpf-next/arch/arm64/boot/dts/marvell/mmp/Makefile`
- Purpose: subordinate Kbuild manifest for the Marvell MMP DTS subtree.
- Important symbols/configuration: `CONFIG_ARCH_MMP` currently builds a single DTB, `pxa1908-samsung-coreprimevelte.dtb`.
- Dependencies/integration role: included via `subdir-y += mmp` from the parent Marvell Makefile and only emits targets when `CONFIG_ARCH_MMP` is enabled.
- Risks/study notes: tiny file, but it shows Marvell DTS build coverage is split across architecture families rather than one monolithic config.

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/Makefile`
- Purpose: large Kbuild manifest for MediaTek ARM64 DTBs/DTBOs, including overlay-capable builds and composite DTB assembly.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_MEDIATEK)` lists many base DTBs and overlays (`.dtbo`); variables like `mt7986a-bananapi-bpi-r3-emmc-nand-dtbs := ...` define composite images assembled from a base DTB plus one or more overlays; `DTC_FLAGS_* := -@` enables symbol generation needed for overlay resolution.
- Dependencies/integration role: this is the build wiring for Mediatek board coverage and overlay packaging; combined targets such as `...-emmc-nand.dtb` depend on both the base tree and overlay fragments being built with compatible symbols.
- Risks/study notes: this file carries more logic than a simple DTB list, so ordering and naming matter; forgetting `-@` on an overlay-capable base DTS breaks overlay application; composite target variables are effectively build recipes encoded in Make syntax, not just inventory.

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt2712-pinfunc.h`
- Purpose: MediaTek MT2712 pin function binding header that maps each pin and alternate function into the encoded form expected by MTK pinctrl consumers.
- Important symbols/configuration: every macro uses `MTK_PIN_NO(n) | func` and depends on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO`; the visible table covers EINT, PWM, USB VBUS/IDDIG, keypad, camera clocks, NAND/MSDC/NOR, GBE, UART, SPI, I2S/TDM/PCM/MRG, JTAG/DFD/UDI, PCIe, watchdog, and many debug monitor alternatives.
- Dependencies/integration role: DTS pinctrl states use these macros as compact encodings rather than raw register tuples; the actual bit layout is abstracted by the shared MediaTek pinctrl binding helper macro.
- Risks/study notes: unlike the NXP pinfunc headers, this file encodes only pin number plus function selector, so electrical settings live elsewhere; many pins intentionally alias TX/RX or multiple audio buses, making function choice semantically tricky; debug/DFD/UDI alternatives suggest some modes are manufacturing or bring-up oriented rather than normal runtime use.
