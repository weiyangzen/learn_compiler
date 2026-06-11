## `sources/bpf-next/include/dt-bindings/clock/gxbb-aoclkc.h`
DT binding ABI for Amlogic GXBB always-on clock IDs. It exports a compact 0..13 namespace for AO peripherals and the 32K chain (`CLKID_AO_32K_PRE/DIV/SEL/32K`), consumed by AO clock-controller drivers and DTS clock specifiers; risk is confusing this separate AO domain with the main GXBB clock domain, so study it as a small self-contained always-on island.

## `sources/bpf-next/include/dt-bindings/clock/gxbb-clkc.h`
Main GXBB clock-tree ID map with a large flat namespace covering PLLs, fixed-factor clocks, muxes/dividers, peripheral gates, video clocks, and AO-visible clocks, ending at `CLKID_ACODEC` 206. Integration is via Meson clock drivers and DT consumers that pass these numeric IDs; ABI stability matters because ranges are dense but not perfectly ordered, and there are mixed functional groups plus embedded subchains like VCLK/VCLK2 and SD/eMMC clock trees that are best studied by subsystem.

## `sources/bpf-next/include/dt-bindings/clock/hi3516cv300-clock.h`
HiSilicon Hi3516CV300 binding with two visible namespaces: core CRG clocks `0..21` and a separate sysctrl CRG `HI3516CV300_WDT_CLK` at `1`. Consumers depend on using the right provider node because numbers repeat across domains; study note: the file is short, but the repeated low IDs make controller context part of the ABI.

## `sources/bpf-next/include/dt-bindings/clock/hi3519-clock.h`
Simple Hi3519 clock ID list for major peripheral gates such as FMC, SPI, UART, PWM, DMA, Ethernet, and USB. IDs start at 1 rather than 0, so code must not assume zero-based dense numbering; integration is straightforward through the matching HiSilicon CRG driver.

## `sources/bpf-next/include/dt-bindings/clock/hi3559av100-clock.h`
Large Hi3559AV100 binding split into fixed-rate IDs, peripheral IDs, mux clocks, gate clocks, “complex” composite clocks, PLL clocks, and `HI3559AV100_CRG_NR_CLKS`, plus a second SHUB clock namespace with its own sources and outputs. This is a multi-controller ABI where numeric ranges convey category rather than linear topology; major risks are alias-free but sparse numbering, SHUB/domain confusion, and needing to track special fixed-rate names like `187p5M` or `74p25M`.

## `sources/bpf-next/include/dt-bindings/clock/hi3620-clock.h`
Hi3620 clock IDs are explicitly grouped into fixed/factor clocks, muxes, dividers, gates, then a small CIU-clock sub-namespace and `HI3620_NR_CLKS`. Drivers and DTS users rely on those category boundaries, and the separate CIU IDs (`0..3`) are a visible integration wrinkle worth keeping distinct from the main 1..218 space.

## `sources/bpf-next/include/dt-bindings/clock/hi3660-clock.h`
Hi3660 exposes several independent namespaces in one header: `crgctrl`, `pmuctrl`, `pctrl`, `sctrl`, `iomcu`, and stub clocks. The file’s purpose is ABI unification for DTS includes, but integration depends on matching each numeric set to the correct provider node; the main risk is treating the shared low-valued IDs in different blocks as globally unique.

## `sources/bpf-next/include/dt-bindings/clock/hi3670-clock.h`
Hi3670 is an expanded multi-domain binding with stub, CRG, SCTRL, PMUCTRL, PCTRL, IOMCU, MEDIA1, and MEDIA2 clock ID spaces. Important symbols include many mux/div/gate triplets and subsystem-specific media clocks; study it by provider block, because repeated `0..n` numbering across blocks is intentional and ABI-sensitive.

## `sources/bpf-next/include/dt-bindings/clock/hi6220-clock.h`
Hi6220 collects several providers into one header: AO, sysctrl, media, power controller, and ACPU sctrl clocks. Integration depends on the consumer binding to the right node for each domain, and the file’s mix of fixed clocks, muxes, dividers, and gates makes it useful to study per controller rather than as one flat tree.

## `sources/bpf-next/include/dt-bindings/clock/hip04-clock.h`
Very small HiP04 binding: three fixed/factor clocks plus `HIP04_NR_CLKS` 64. The sparse count suggests driver-side tables sized for future or internal entries; risk is assuming only visible IDs exist when the provider may reserve a larger clock array.

## `sources/bpf-next/include/dt-bindings/clock/histb-clock.h`
HiSTB binding defines one namespace for core CRG clocks and another for MCU CRG clocks. Peripheral coverage is broad but straightforward; the main integration risk is that MCU CRG IDs restart at 1, so the provider phandle, not the raw integer, disambiguates the ABI.

## `sources/bpf-next/include/dt-bindings/clock/hix5hd2-clock.h`
HiX5HD2 groups fixed-rate clocks, mux clocks, gate/reset IDs, composite “complex” clocks, and `HIX5HD2_NR_CLKS` 256. It is a sparse ABI where some IDs are semantic categories rather than direct hardware order, so study the large jumps (`64`, `128`, `192`) as intentional block boundaries.

## `sources/bpf-next/include/dt-bindings/clock/imx1-clock.h`
i.MX1 binding is a compact flat enumeration from `IMX1_CLK_DUMMY` through `IMX1_CLK_USBD_GATE`, capped by `IMX1_CLK_MAX`. DT consumers and the i.MX1 CCM driver use these IDs as stable indices; risk is low, but the list mixes sources, derived clocks, and gates in one namespace.

## `sources/bpf-next/include/dt-bindings/clock/imx21-clock.h`
i.MX21 clock IDs cover sources, gates, muxes, dividers, peripheral roots, and many IPG/HCLK gates, ending at `IMX21_CLK_MAX`. Integration is standard for Freescale/NXP CCM drivers, but study notes should separate “topology” clocks from per-device gate clocks to avoid losing structure in the long flat list.

## `sources/bpf-next/include/dt-bindings/clock/imx27-clock.h`
i.MX27 extends the earlier i.MX style with more buses, muxes, and gate variants, including separate IPG, AHB, and baud gates for the same peripherals. ABI risk comes from the dense flat namespace and similar names (`SSI*_IPG_GATE` vs `SSI*_BAUD_GATE`), so subsystem grouping is the easiest way to study it.

## `sources/bpf-next/include/dt-bindings/clock/imx5-clock.h`
Large i.MX5 binding spanning fundamental buses, UART/ESDHC/ECSPI/USB clock roots, many peripheral gates, display/audio/video clocks, PLL switches, and output clocks up to `IMX5_CLK_END`. Consumers rely on a single global enum, but the file really encodes clock-tree topology plus gate control; notable risks are historical holes, overlapping display/audio concepts, and needing to track root/pred/podf/gate layers separately.

## `sources/bpf-next/include/dt-bindings/clock/imx6qdl-clock.h`
The i.MX6Q/DL binding is a major ABI header with hundreds of IDs for PLLs, PFDs, muxes, podfs, roots, and peripheral gates shared across Quad and DualLite/Solo variants. Important quirks include the shared value at `116` (`IMX6Q_CLK_ECSPI5` vs `IMX6DL_CLK_I2C4`) and the flat intermixing of topology and gates; study by clock family and variant-specific aliases.

## `sources/bpf-next/include/dt-bindings/clock/imx6sl-clock.h`
i.MX6SL defines PLLs, bypasses, selectors, podfs, roots, gates, and major display/audio/memory clocks up to `IMX6SL_CLK_END`. The namespace is linear and conventional for the platform, but consumers must distinguish similarly named source/root/output stages, especially around LCDIF/EPDC and SPDIF/SSI.

## `sources/bpf-next/include/dt-bindings/clock/imx6sll-clock.h`
i.MX6SLL follows the i.MX6 style with PLL/bypass entries, selectors, podfs, CCGR gate blocks, LDB display clocks, external audio clocks, GPIO clocks, and `IMX6SLL_CLK_END`. The file doubles as a map of CCGR groups, so integration study should separate top-tree clocks from CCGR-derived gates.

## `sources/bpf-next/include/dt-bindings/clock/imx6sx-clock.h`
i.MX6SX is a very broad CCM enum covering PLLs, muxes, podfs, display/media/network roots, CAN/ECSPI/UART selections, and numerous CCGR gates. It is consumed as a stable numeric ABI by DTS and the clock driver; risk is mostly maintenance complexity because similarly named root/podf/output entries are easy to confuse.

## `sources/bpf-next/include/dt-bindings/clock/imx6ul-clock.h`
i.MX6UL/ULL clock IDs cover the standard PLL and bypass tree plus NAND/GPMI, SAI, SIM, LCDIF, ECSPI, many UARTs, and ULL-only additions (`IMX6ULL_*`). This mixed UL/ULL header is convenient for shared code but risky if a consumer assumes every ID exists on every derivative; study the `IMX6ULL_` tail as a variant extension.

## `sources/bpf-next/include/dt-bindings/clock/imx7d-clock.h`
i.MX7D is an especially detailed root-clock binding: each major clock has source, clock-gate, divider, and pre-divider IDs, alongside PLL outputs, LVDS, watchdog, SDMA, OCRAM, and many peripheral roots. Integration is highly structural rather than just “gate IDs”; study it as a generated-looking root-clock matrix where name suffixes (`_SRC`, `_CG`, `_DIV`, `_PRE_DIV`) are part of the ABI meaning.

## `sources/bpf-next/include/dt-bindings/clock/imx7ulp-clock.h`
i.MX7ULP groups clocks by hardware block (`SCG1`, `PCC2`, `PCC3`, `SMC1`) with separate local namespaces and end markers. The dependency is on the right provider block, not global uniqueness, and the main study point is that this file models multiple clock controllers rather than one monolithic CCM.

## `sources/bpf-next/include/dt-bindings/clock/imx8-clock.h`
This header is not a SoC-global tree but a set of LPCG and ACM local clock IDs for i.MX8 subsystems (`LSIO`, `Connectivity`, `ADMA`, `ACM`). Integration role is to index per-block gate/control bits in DT, so risks are domain confusion and assuming these values are comparable across controller types.

## `sources/bpf-next/include/dt-bindings/clock/imx8-lpcg.h`
Tiny helper header defining LPCG bit offsets (`0,4,8,...,28`) rather than clock-tree IDs. Drivers likely use these as field positions inside LPCG register programming; risk is treating them as consumer-facing enumerations when they are really low-level layout constants.

## `sources/bpf-next/include/dt-bindings/clock/imx8mm-clock.h`
i.MX8MM clock binding enumerates PLL references, PLL outputs, common fractional outputs (`SYS_PLL1_*`, `SYS_PLL2_*`), core sources/dividers, bus roots, and many IP-specific roots/gates through `IMX8MM_CLK_END`. This is a dense ABI for the 8M Mini CCM; study notes should separate global synthesized frequencies from root clocks and remember that later `*_CG` entries are gate views of already-defined PLL slices.

## `sources/bpf-next/include/dt-bindings/clock/imx8mn-clock.h`
i.MX8MN is similar to 8MM but adds aliases where video and VPU names collapse onto reused IDs (`VIDEO_PLL1 == VIDEO_PLL`, `VPU_PLL == M7_ALT_PLL`). Those aliases are the main risk and study point: the ABI preserves numeric identity while exposing alternate subsystem names, so tooling should not assume one macro name maps to one unique value.

## `sources/bpf-next/include/dt-bindings/clock/imx8mp-clock.h`
i.MX8MP is a large multi-domain 8M Plus binding with core/bus/media/NPU/audio roots, many derived fixed outputs, and a second `AUDIOMIX` namespace at the end. Notable details are the commented-out `SAI4` slot and the alias `IMX8MP_CLK_AUDIO_AHB_ROOT = IMX8MP_CLK_AUDIO_ROOT`; integration must respect the separate main CCM and audiomix provider spaces.

## `sources/bpf-next/include/dt-bindings/clock/imx8mq-clock.h`
i.MX8MQ enumerates ANAMIX PLL internals, many CCM roots, CCGR roots, display/CSI/DSI clocks, and monitoring clocks up to `IMX8MQ_CLK_END`. The namespace includes visible numbering gaps and late-added IDs, which is normal ABI preservation; study it as a history-bearing flat enum where insertion order no longer matches conceptual hierarchy.

## `sources/bpf-next/include/dt-bindings/clock/imx8ulp-clock.h`
i.MX8ULP collects multiple controller-local enums (`CGC1`, `CGC2`, `PCC3`, `PCC4`, `PCC5`, `LPAV SIM`) in one include file. The important integration detail is repeated numbering across blocks and a mix of clock-tree, gate, and DMA-channel-associated clocks, so every ID only makes sense together with its provider.

## `sources/bpf-next/include/dt-bindings/clock/imx93-clock.h`
i.MX93 clock IDs cover PLL/PFD outputs, A55/M33/bus clocks, a large peripheral set, many explicit gate clocks, and a few IMX91-specific aliases near the tail. The mixed `IMX93_*` and `IMX91_*` names are the standout risk: ABI reuse across close derivatives is visible in the header, so consumers must not overfit names to one exact SoC string.

## `sources/bpf-next/include/dt-bindings/clock/imxrt1050-clock.h`
i.MX RT1050 binding is smaller and more MCU-oriented, covering major PLL/PFD sources, muxes, podfs, a few root clocks, DMA, and LCDIF/SEMC/USDHC outputs. Integration is still DTS-to-CCM ABI, but the study focus is on pre-periph/periph and display/UART/USDHC selection rather than huge gate matrices.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4725b-cgu.h`
JZ4725B CGU binding provides a flat clock ID list spanning external sources, PLL, core buses, multimedia blocks, MMC muxing, timers, RTC, and PHY. It is a stable index ABI for the Ingenic CGU driver; study by following the rough top-down clock-tree progression from `EXT/OSC32K/PLL` into bus clocks and then peripheral gates.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4740-cgu.h`
JZ4740 uses the same CGU-enum pattern but documents its ordering policy directly: external clocks, PLLs, muxes/dividers, then gates in register-bit order. That comment is part of the study value because it tells you the numeric layout intentionally mirrors hardware documentation.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4755-cgu.h`
JZ4755 extends the Ingenic flat enum with extra buses (`H0CLK/H1CLK`), audio/video/IPU blocks, and auxiliary CPU/media engines. Integration is conventional for the CGU driver, and the risk is mostly semantic overload in names like `MMC`, `MMC0`, and `MMC1` that represent related but distinct clock nodes.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4760-cgu.h`
JZ4760 adds dual PLLs, more bus layers (`HCLK/SCLK/H2CLK`), multiple MMC outputs, audio-serial muxes, GPS/GPU/VPU, low-power clocking, and DMA variants. The header is still a single flat ABI, but study notes should track mux-origin clocks like `MMC_MUX` and `SSI_MUX` separately from the terminal peripheral clocks.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4770-cgu.h`
JZ4770 further expands the CGU with multiple H/C bus clocks, multiple MMC muxes, PCM muxes, more I2C, AUX, and B/DMA-like units. The structure is still topological, so the best reading order is source/pll, bus, mux, peripheral, then always-on/RTC tails.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4780-cgu.h`
JZ4780 is the richest Ingenic CGU header here, with four PLLs, CPU/cache/AHB/PCLK/DDRx roots, multiple pixel and audio PLL subtrees, many peripheral gates, and late SoC blocks such as GPVLC, DES, X2D, and CORE1. The file’s comment again states its ordering model, which is the key study aid for navigating a long flat ABI.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,sysost.h`
This header defines OST timer clock indices for per-CPU/global timers and event timers, including legacy aliases where `OST_CLK_PERCPU_TIMER` equals timer0 and `OST_CLK_EVENT_TIMER` equals event timer1. Integration risk is alias confusion: several names intentionally share values, so driver behavior depends on which timer bank a consumer is addressing.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,tcu.h`
Minimal TCU binding for timer channels 0..7 plus WDT and OST clocks. It is a straightforward DT ABI, but the study note is that it models logical timer outputs rather than source-tree structure.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,x1000-cgu.h`
X1000 CGU binding mirrors the later Ingenic pattern: external/PLL roots, CPU and bus clocks, MMC muxing, storage/serial/I2C/UART timers, RTC, and audio PLL nodes. The header comment explains the ordering strategy, which is the best guide for understanding how driver tables likely line up with the enum.

## `sources/bpf-next/include/dt-bindings/clock/ingenic,x1830-cgu.h`
X1830 is an x1000-style CGU enum with extra PLLs (`EPLL`, `VPLL`) and modern peripheral mix such as DTRNG and more SMBus lines. The integration role is unchanged, but study should note the evolutionary continuity with earlier Ingenic headers: same ordering discipline, more clocks.

## `sources/bpf-next/include/dt-bindings/clock/intel,agilex5-clkmgr.h`
Agilex5 clock-manager binding groups fixed-rate clocks, PLL outputs, fixed-factor clocks, gate clocks, and `AGILEX5_NUM_CLKS`. It is a clean vendor ABI for the FPGA/SoC clock manager; study notes should track the transition from oscillator/PLL sources to gated fabric/peripheral clocks, especially the dense gate block `32..81`.

## `sources/bpf-next/include/dt-bindings/clock/intel,lgm-clk.h`
Intel LGM defines PLL source clocks, derived clocks, miscellaneous clocks, then several gate-clock banks. Important details are alias macros like `LGM_CLK_CQEM = LGM_CLK_SW`, `LGM_CLK_EMMC5 = LGM_CLK_NOC4`, and `LGM_CLK_SATA = LGM_CLK_PCIE`; the risk is assuming every name is unique when some are compatibility aliases.

## `sources/bpf-next/include/dt-bindings/clock/k210-clk.h`
Kendryte K210 binding is a simple flat list of SoC clock IDs for CPU, SRAMs, AI/DMA/FFT, APB domains, serial audio, timers, crypto, GPIO/UART, and RTC, capped by `K210_NUM_CLKS`. The comment explicitly says values are arbitrary, so unlike some other vendors these are pure ABI indices, not register or topology encodings.

## `sources/bpf-next/include/dt-bindings/clock/lochnagar.h`
Lochnagar defines a small set of board-level clock endpoints such as codec master clocks, DSP clock input, PSIA clocks, SPDIF/ADAT, and general-purpose clock outputs. This is less a SoC tree than a board/audio routing ABI; the study focus is which functional sink or output each ID represents.

## `sources/bpf-next/include/dt-bindings/clock/loongson,ls1x-clk.h`
Loongson LS1X is a tiny clock-tree ID set for PLL, CPU, display controller, AHB, and APB, with `CLK_NR_CLKS` derived from the last ID. Integration is simple and low risk; the main note is that the count macro is part of driver sizing assumptions.

## `sources/bpf-next/include/dt-bindings/clock/loongson,ls2k-clk.h`
This header actually contains two related ABIs: one flat Loongson2 list of PLLs/clocks/gates and a second LS2K0300-specific set with divisors, scales, and gates. Consumers must bind to the correct derivative, and study should treat the second half as a separate clock-controller model rather than an extension of the first.

## `sources/bpf-next/include/dt-bindings/clock/lpc18xx-ccu.h`
LPC18xx CCU constants are raw register offsets for CCU1/CCU2 clocks, not dense clock IDs; names like `CLK_CPU_USB0` or `CLK_APB3_I2C1` encode bus and register position. The big integration risk is low-level coupling: these macros are effectively hardware layout constants, and the file uses very generic names with no include guard, so collisions or multiple inclusion are easier than in most DT-binding headers.

## `sources/bpf-next/include/dt-bindings/clock/lpc18xx-cgu.h`
LPC18xx/43xx CGU base-clock IDs enumerate base domains like `BASE_CPU_CLK`, `BASE_USB0_CLK`, and `BASE_AUDIO_CLK`, ending at `BASE_CLK_MAX`. This is a small routing/control ABI, but it also lacks an include guard and uses generic `BASE_*` names, so namespace hygiene is the main visible risk.

## `sources/bpf-next/include/dt-bindings/clock/lpc32xx-clock.h`
LPC32xx provides one namespace for system-control clocks and a second small USB-clock namespace. Integration depends on the provider block because both spaces start at low numbers, and the study note is that the header models clock-gate groups more than a synthesized tree.

## `sources/bpf-next/include/dt-bindings/clock/lsi,axm5516-clks.h`
AXM5516 binding lists PLLs, divisors, derived clocks, and final outputs in a compact flat namespace. It is consumed by the Axxia clock driver; study is easiest if you track the progression `PLL -> DIV -> final clock`, since names like `FAB_PLL`, `FAB_DIV`, and `FAB` are deliberately layered.

## `sources/bpf-next/include/dt-bindings/clock/marvell,mmp2-audio.h`
Tiny MMP2 audio-clock binding with three IDs: system clock and two SSPA clocks. It is a focused DT ABI for the audio clock provider, with minimal risk beyond keeping it separate from the much larger general MMP2 clock namespace.

## `sources/bpf-next/include/dt-bindings/clock/marvell,mmp2.h`
MMP2/MMP3 binding mixes fixed clocks/PLLs, APB peripherals, and AXI peripherals in one long namespace, including a few MMP3 aliases to reused MMP2 values. The header is straightforward but historically layered; study by section headers and watch for cross-SoC aliases like `MMP3_CLK_GPU_BUS`.

## `sources/bpf-next/include/dt-bindings/clock/marvell,pxa168.h`
PXA168 clock IDs cover fixed clocks/PLLs and APB/AXI peripheral clocks, with many pre-divided PLL outputs named directly as distinct IDs. Integration is standard DT-to-clock-driver ABI; the useful study point is how much of the clock tree is surfaced as stable software-visible derived clocks.

## `sources/bpf-next/include/dt-bindings/clock/marvell,pxa1908.h`
PXA1908 exposes PLL and gate-like PLL states first, then separate namespaces for APBC, APBCP, and APMU peripherals. This is a multi-provider or multi-register-block style header; risk is low-level confusion because several sections restart numbering from `1`.

## `sources/bpf-next/include/dt-bindings/clock/marvell,pxa1928.h`
PXA1928 defines clock IDs as `control register offset/4`, explicitly documented in the comment, for APB and AXI peripherals. That makes the ABI layout-derived rather than dense/sequential; it is robust for register mapping but risky if any code assumes small contiguous indices.

## `sources/bpf-next/include/dt-bindings/clock/marvell,pxa910.h`
PXA910 is a PXA168-style binding with fixed PLL outputs followed by APB and AXI peripheral clocks. The file is simple, but study should note the repeated structural pattern across PXA families, which likely aligns with shared driver logic and DT conventions.

## `sources/bpf-next/include/dt-bindings/clock/maxim,max77620.h`
Single-clock PMIC binding for `MAX77620_CLK_32K_OUT0` plus a total-count macro. Integration role is tiny but ABI-critical because PMIC fixed clocks are typically referenced directly by board DTS files.

## `sources/bpf-next/include/dt-bindings/clock/maxim,max77686.h`
MAX77686 exposes three fixed-rate PMIC clocks (`AP`, `CP`, `PMIC`) and a count macro. There is no topology here, just stable consumer-facing outputs; low risk aside from preserving the numbering.

## `sources/bpf-next/include/dt-bindings/clock/maxim,max77802.h`
MAX77802 is another PMIC fixed-clock header, this time with two 32K outputs and a count. The study note is simply that these PMIC headers define exported endpoints, not internal clock trees.

## `sources/bpf-next/include/dt-bindings/clock/maxim,max9485.h`
MAX9485 names one master clock output and three clock-output IDs, likely for a dedicated clock-generator/mux device. Integration is by board DTS consumers; the only real risk is interpreting the relationship between `CLKOUT`, `CLKOUT1`, and `CLKOUT2` incorrectly because the header does not encode semantics beyond naming.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-apmixedsys.h`
MT6735 APMIXEDSYS binding is a short PLL list for the analog mixed-signal block. It is typically upstream of TOPCKGEN selections, so the study role is to treat these as root synthesizers feeding the larger SoC clock tree.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-imgsys.h`
MT6735 IMGSYS enumerates image/camera subsystem gates such as `SMI_LARB2`, `CAM_CAM`, `SEN_TG`, and `FD`. This is a local subsystem gate ABI, consumed by the image clock provider rather than the top clock mux logic.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-infracfg.h`
MT6735 INFRACFG provides infra-domain gate IDs for debug, GCE, CPU/memory helpers, modem interfaces, keypad, timers, and PMIC links. It is a mid-level infrastructure-gate namespace; study it as bus/support clocks rather than peripheral function clocks.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-mfgcfg.h`
Single-entry MT6735 MFGCFG binding for `CLK_MFG_BG3D`. This is a minimal GPU-manufacturing domain gate ABI with essentially no topology, but it still needs stable numbering for DT consumers.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-pericfg.h`
MT6735 PERICFG lists many peripheral gates for PWM, USB, DMA, MSDC, UART, I2C, AUXADC, SPI, and infrared. It is a classic peripheral-gate namespace, and the main study note is that MediaTek splits clock IDs across many controller-specific headers rather than one monolith.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-topckgen.h`
MT6735 TOPCKGEN is the central mux/divider and derived-clock header, exposing fixed derived PLL branches, then selector IDs for almost every major clock domain. Integration depends on combining it with APMIXEDSYS and subsystem gate headers; study should separate “derived fixed outputs” (`SYSPLL*`, `UNIVPLL*`, etc.) from the later `*_SEL` mux controls.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-vdecsys.h`
MT6735 VDECSYS is a tiny local gate namespace for the video decoder core and its SMI LARB. It is a narrow subsystem ABI, with low risk beyond preserving the two IDs.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-vencsys.h`
MT6735 VENCSYS provides video-encoder and JPEG subsystem gate IDs. Like VDECSYS and IMGSYS, it integrates as a local clock-provider enum rather than a top-tree description.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6795-clk.h`
MT6795 is a large consolidated MediaTek binding spanning TOPCKGEN, APMIXED_SYS, INFRA_SYS, PERI_SYS, MFG, MM_SYS, VDEC_SYS, and VENC_SYS. It mixes root-derived clocks, muxes, and local gate domains in one file, so the main risk is cross-domain confusion; study by section headers because numbering restarts within each provider block.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt7981-clk.h`
MT7981 is another multi-block MediaTek binding covering TOPCKGEN, INFRACFG, APMIXEDSYS, two SGMIISYS instances, and ETHSYS. Important symbols are the many pre-divided top clocks and selector IDs plus very small local SGMII/Ethernet gate domains; integration is highly provider-specific, and study is easiest if you treat networking-related clocks (`NET*`, `SGM*`, `ETH_*`) as the file’s dominant theme.
