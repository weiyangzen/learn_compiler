## `sources/bpf-next/arch/arm/boot/dts/mediatek/mt2701-pinfunc.h`
- Purpose: declarative pinmux binding header for the MediaTek MT2701 DTS layer; each macro encodes a physical pin number plus an alternate-function selector for use in device tree pinctrl nodes.
- Important symbols: `MT2701_PIN_*__FUNC_*` macros dominate the file; encoding depends on `MTK_PIN_NO()` from `dt-bindings/pinctrl/mt65xx.h`, with the low bits carrying the mux function index.
- Dependencies: relies on the shared MediaTek dt-binding helper header and on consumers in DTS/DTSI files that reference these symbolic pin/function names.
- Integration role: this is ABI-like data for board descriptions, covering many peripheral muxes visible here: PWRAP, SPI0/1/2, UARTs, I2S/PCM, MSDC, PCIe sideband pins, HDMI, Ethernet, JTAG, PWM, I2C, and debug monitor routes.
- Risks: visible data-quality hazards include `MT2701_PIN_79_URXD0__FUNC_` with an empty function suffix, inconsistent `GPIO` vs `GPI` naming on pins 91-100, and many high mux values (`10`, `11`, `14`) that make manual auditing error-prone. Because this is a flat macro table, mistakes silently propagate into DTS builds.
- Study notes: treat it as a generated pin catalog; for any board-level analysis, group pins by subsystem and watch for reversible signal pairs (`MI`/`MO`, `URXD`/`UTXD`) and multiple pins exposing the same PCIe or debug functions.

## `sources/bpf-next/arch/arm/boot/dts/microchip/Makefile`
- Purpose: Kbuild manifest for Microchip ARM device trees under `arch/arm/boot/dts/microchip`.
- Important configuration: `DTC_FLAGS_<board> := -@` enables symbol generation needed for overlays on the listed AT91/SAMA boards; `dtb-$(CONFIG_...) += ...` binds DTB outputs to SoC Kconfig selections.
- Dependencies: depends on kernel Kbuild `dtb-*` conventions, `dtc`, and matching `.dts` sources elsewhere in the directory tree.
- Integration role: gates which Microchip DTBs get built for AT91RM9200, AT91SAM9, SAM9X60, SAM9X7, SAM_V7, SAMA7D65, SAMA7G5, and LAN966 families.
- Risks: overlay-capable boards are opt-in one by one; adding a new overlay-capable DTS without matching `DTC_FLAGS_* := -@` will produce incomplete overlay metadata. Long board lists are also easy to drift from actual source inventory.
- Study notes: this file is pure build wiring; the signal to extract is board-family coverage and which boards explicitly support overlays.

## `sources/bpf-next/arch/arm/boot/dts/microchip/sama5d2-pinfunc.h`
- Purpose: pin-function encoding table for SAMA5D2-family DTS pinctrl usage.
- Important symbols: `PINMUX_PIN(no, func, ioset)` packs pin number, mux function, and I/O set into one integer; `PIN_PAx/PBx/...` macros define numeric pins and `PIN_*__<FUNC>` macros define selectable roles.
- Dependencies: self-contained encoding plus DTS consumers; no external include is visible here.
- Integration role: provides board DTS files with symbolic mux choices across SDMMC, QSPI, SPI, FLEXCOM, timer I/O, NAND/EBI, LCD, GMAC, I2SC, PDMIC, ISC, CAN, UART, and JTAG-related pins.
- Risks: the file is dense and table-driven, so copy/paste mistakes are hard to detect. Multiple `ioset` values for the same peripheral mean that choosing the wrong alias can route to the wrong pin bank even when the function name looks correct.
- Study notes: the key semantic difference from older i.MX-style headers is the explicit `ioset` field; when comparing candidate muxes, inspect both function number and ioset, not just the textual function suffix.

## `sources/bpf-next/arch/arm/boot/dts/microchip/sama7d65-pinfunc.h`
- Purpose: SAMA7D65 pinmux binding header for device tree users.
- Important symbols: same `PINMUX_PIN(no, func, ioset)` scheme as SAMA5D2, but with a newer peripheral mix including more `FLEXCOM`, `I2SMCC`, `PDMC`, `LCDC`, `SDMMC2`, and dual GMAC-style pin groups.
- Dependencies: consumed by DTS pinctrl definitions; no local logic beyond macro encoding.
- Integration role: maps SAMA7D65 package pins to multiplexed controller endpoints and exposes alternative iosets for the same function block.
- Risks: visible naming anomalies suggest audit value: `PIN_PA16__SDMMCo_CD` likely contains a typo, `PIN_PD20__PFLEXCOM6_IO2` has an extra `P`, `PIN_PC11__D3` is accidentally declared as `PIN_PC10__D3`, and some pins carry many overlapping audio/debug/timer roles. These are exactly the kinds of header defects that compile but misroute hardware.
- Study notes: compared with SAMA5D2, this file shows broader multiplexing depth and more ioset variants; for board work, confirm exact macro spelling rather than assuming family-to-family consistency.

## `sources/bpf-next/arch/arm/boot/dts/microchip/sama7g5-pinfunc.h`
- Purpose: SAMA7G5 pinmux macro catalog for DTS users.
- Important symbols: `PINMUX_PIN` plus a very large set of `PIN_*__FUNC` macros; visible peripherals include `SDMMC0/1/2`, `FLEXCOM0-11`, `G0/G1` Ethernet groups, `I2SMCC`, `PDMC`, `ISC`, `QSPI0/1`, CAN, PWM, and timer channels.
- Dependencies: device tree pinctrl consumers; no other visible include dependencies.
- Integration role: this is the authoritative symbolic mux namespace for SAMA7G5 board DTS files and build-time pinctrl descriptions.
- Risks: high macro volume and many cross-family aliases increase maintenance risk. Visible oddities include likely spelling inconsistencies such as `PWMIF1` vs `PWMFI1`, `PWM_EXTRG1`, and repeated reuse of high ioset numbers (`6`, `7`) for alternate routing. Such issues can survive preprocessing and only fail as wrong hardware behavior.
- Study notes: the file encodes a richer mux topology than SAMA5D2/SAMA7D65. When studying it, track pins by subsystem and ioset lane; the same peripheral often appears in several nonadjacent banks.

## `sources/bpf-next/arch/arm/boot/dts/moxa/Makefile`
- Purpose: minimal Kbuild manifest for MOXART DTS outputs.
- Important configuration: `dtb-$(CONFIG_ARCH_MOXART) += moxart-uc7112lx.dtb`.
- Dependencies: standard kernel `dtb-*` mechanism and the corresponding `moxart-uc7112lx.dts`.
- Integration role: ensures exactly one MOXA/MOXART board DTB is emitted when `CONFIG_ARCH_MOXART` is enabled.
- Risks: single-board coverage means omissions are easy to miss; any new board requires explicit listing here.
- Study notes: this is a leaf makefile with no overlay handling or subdirectory delegation.

## `sources/bpf-next/arch/arm/boot/dts/nspire/Makefile`
- Purpose: Kbuild manifest for TI-Nspire-class ARM DTS outputs.
- Important configuration: `dtb-$(CONFIG_ARCH_NSPIRE)` selects three DTBs: `nspire-cx`, `nspire-tp`, and `nspire-clp`.
- Dependencies: standard Kbuild DTS flow and matching source files.
- Integration role: maps one architecture config to multiple board/product variants.
- Risks: no overlay or grouping metadata; all variants are flat-listed, so variant drift has to be maintained manually.
- Study notes: the naming suggests product-level segmentation rather than SoC-family segmentation.

## `sources/bpf-next/arch/arm/boot/dts/nuvoton/Makefile`
- Purpose: Kbuild manifest for Nuvoton ARM device trees.
- Important configuration: two architecture gates, `CONFIG_ARCH_NPCM7XX` and `CONFIG_ARCH_WPCM450`, with five NPCM7xx DTBs and one WPCM450 DTB.
- Dependencies: standard DTB build rules and board `.dts` files.
- Integration role: partitions Nuvoton support by SoC family and enumerates supported platforms for each.
- Risks: the manifest is simple, but family-specific board coverage is manually curated; missing boards will not build unless added here.
- Study notes: unlike the Microchip/NXP trees, there is no subdirectory split inside this file.

## `sources/bpf-next/arch/arm/boot/dts/nvidia/Makefile`
- Purpose: Kbuild manifest for NVIDIA Tegra ARM board DTBs.
- Important configuration: separate `dtb-$(CONFIG_ARCH_TEGRA_*_SOC)` lists for Tegra20, Tegra30, Tegra114, and Tegra124-era boards.
- Dependencies: Kbuild and a large set of Tegra DTS sources.
- Integration role: maps SoC-generation configs to board-specific DTB outputs, covering vendor tablets, dev kits, Toradex modules, and reference boards.
- Risks: flat enumeration across many product SKUs is maintenance-heavy; board naming often embeds revision or panel variant (`nyan-big-fhd`, `cardhu-a02/a04`), so omissions or wrong suffixes can produce incomplete build coverage.
- Study notes: this file is a good index of supported Tegra board matrix by SoC generation, but it does not describe inheritance or shared DTSI layering.

## `sources/bpf-next/arch/arm/boot/dts/nxp/Makefile`
- Purpose: top-level NXP DTS build dispatcher.
- Important configuration: `subdir-y += imx lpc ls mxs vf`.
- Dependencies: Kbuild subdirectory recursion.
- Integration role: hands off DTB selection to architecture-family-specific makefiles instead of listing DTBs directly.
- Risks: very little local risk, but subdirectory ordering and existence must stay aligned with tree layout.
- Study notes: this file is purely structural; all interesting board selection is downstream.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/Makefile`
- Purpose: large Kbuild manifest for NXP i.MX-family DTBs and some overlay bundles.
- Important configuration: many `dtb-$(CONFIG_SOC_IMX...) += ...` blocks partition outputs by SoC family from i.MX1 through i.MXRT; `*-dtbs := base.dtb overlay.dtbo` variables define composite build targets for overlay-enabled combinations.
- Dependencies: depends on the corresponding DTS/DTBO sources and kernel overlay build support.
- Integration role: central build registry for the `arch/arm/boot/dts/nxp/imx` subtree, including both plain DTBs and paired base-plus-overlay outputs.
- Risks: this file is long enough that duplication and skew are realistic. The overlay section shows subtle coupling, e.g. `imx53-qsrb-hdmi-dtbs` reuses `imx53-qsb-hdmi.dtbo`, so rename/move mistakes could silently break packaging. Massive board lists also make backport conflicts likely.
- Study notes: separate pure DTB lines from `*-dtbs` bundle variables; the latter are the parts that express overlay relationships rather than standalone board artifacts.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx1-pinfunc.h`
- Purpose: i.MX1 pinmux binding header for DTS pinctrl nodes.
- Important symbols: comments define the binary layout of the mux ID tuple; each macro is emitted as two cells, `<pin mux_id>`, e.g. `MX1_PAD_A24__A24 0x00 0x004`.
- Dependencies: consumed by DTS files and by the i.MX1 pinctrl binding semantics described in the file comments.
- Integration role: provides symbolic encodings for primary, alternate, and GPIO modes across ports 1-4, covering address/data bus, CSI, SIM, SSI, UART, SPI, LCD, USB, and timer-related pins.
- Risks: this older format is compact but opaque; the second cell encodes direction and GPIO input/output policy, not just mux mode. Using a visually similar macro with the wrong trailing value can misconfigure pad direction or interrupt behavior.
- Study notes: unlike newer `PINMUX_PIN()` tables, these macros are already expanded tuples. The header comments are essential because the numeric literals are not self-describing.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx25-pinfunc.h`
- Purpose: i.MX25 pin-function catalog for DTS, including mux register, pad config register, input select register, mux mode, and input daisy value.
- Important symbols: macros are five-cell tuples like `MX25_PAD_*  mux_reg conf_reg input_reg mux_mode input_val`; comments call out silicon/documentation quirks, especially required `SION` cases for ESDHC command pins and wrong reference-manual CAN naming.
- Dependencies: consumed by i.MX25 DTS pinctrl nodes and by the SoC-specific pinctrl driver interpretation of these five cells.
- Integration role: exposes mux options across memory bus, SIM, FEC, CSPI, UART, LCDC, CSI, USB, keypad, SDHC/ESDHC, CAN, and audio pins; compatibility aliases at the end preserve older macro names for out-of-tree users.
- Risks: this header visibly encodes hardware errata/workarounds in macro values, so “simplifying” modes can break SD detection. It also embeds documentation corrections; users who trust the reference manual over this header may pick the wrong function. Alias compatibility macros can mask migration debt.
- Study notes: this is the richest of the visible i.MX headers because it mixes data with rationale. The comments around `SION` and manual mistakes are part of the effective ABI.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx27-pinfunc.h`
- Purpose: i.MX27 pinmux binding header using the older two-cell `<pin mux_id>` representation.
- Important symbols: the header comment explains the mux ID bit layout, including function select, direction, GPIO output config, and GPIO input config A/B. Macros cover ports 1-6.
- Dependencies: DTS consumers plus the i.MX27 pinctrl binding semantics described in the comments.
- Integration role: maps pads to LCD, USB host/OTG, CSI, SD/MMC, SSI, UART, CSPI, FEC, ATA/PCMCIA, I2C, keypad, NAND, and ETM trace functions.
- Risks: as with i.MX1, the mux IDs carry more than alternate-function choice. Misreading a macro as “just mux select” can create wrong drive direction or GPIO interrupt setup. The table is large and mixes debug/trace and functional muxes heavily, so accidental collisions are easy.
- Study notes: the visible pattern is that alternate modes are often named by subsystem-specific reuse of the same pins, especially USB/FEC/ATA trace overlaps. For board study, the comments describing the mux-ID bitfields are the first thing to internalize.
