## `sources/bpf-next/include/dt-bindings/pinctrl/mt8365-pinfunc.h`
Purpose: generated-style DT binding constants for MediaTek MT8365 pin multiplexing. Each macro encodes one pin number plus one alternate-function selector for use in device tree pinctrl states.

Important symbols/configuration: `MT8365_PIN_<n>_<name>__FUNC_<func>` expands to `(MTK_PIN_NO(n) | mux)`, so the low bits carry mux mode and `MTK_PIN_NO()` supplies the pin identity. The file covers pins `0..144` and exposes many subsystem mappings: DPI/DSI/LCM display pins, I2S/PCM/TDM audio, SPI/I2C/UART, MSDC/eMMC/SD, JTAG/debug, Wi-Fi/BT/connectivity, and assorted test/monitor routes like `DBG_MON_A*`/`DBG_MON_B*`.

Dependencies/integration role: depends on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO()`. This is a pure interface header consumed by DTS/DTSI files and MediaTek pinctrl drivers; it defines the stable token vocabulary that board descriptions use.

Risks: very large flat macro tables are hard to audit; collisions or swapped function names are difficult to spot manually. Multiple pins expose debug/test/JTAG paths, so board DTS mistakes can silently steal pins from functional peripherals. Some pins intentionally offer mirrored IO roles (`SPI_MI`/`SPI_MO`, UART RX/TX swaps), which increases configuration ambiguity.

Study notes: read it as a mux catalog, not executable logic. Grouping by pin ranges helps: early pins focus on display/audio/ext interfaces, midrange covers keypad/SPI/JTAG/UART/audio/I2C/camera, later ranges cover storage, PCM/I2S/DMIC/TDM, then connectivity control pins.

## `sources/bpf-next/include/dt-bindings/pinctrl/nomadik.h`
Purpose: small constant set for Nomadik/Ux500-style pin configuration properties in device tree.

Important symbols/configuration: separate enums describe active input/output state (`INPUT_*`, `OUTPUT_*`, `DIR_OUTPUT`), sleep-mode behavior (`SLPM_*` families), wakeup enable, GPIO mode, and sleep pull-disconnect. Values are compact integers rather than bitmasks, so bindings likely interpret them as field values.

Dependencies/integration role: standalone header with no includes. It serves as shared ABI between DTS files and the Nomadik pinctrl binding/parser.

Risks: several domains reuse the same numeric values with different meanings (`0/1/2` recur across active mode, sleep mode, output levels), so using the wrong constant family would still preprocess successfully but change semantics. There is no namespace beyond macro naming.

Study notes: treat these as per-property enums, not combinable flags unless the binding explicitly says so.

## `sources/bpf-next/include/dt-bindings/pinctrl/omap.h`
Purpose: OMAP pinctrl DT constants for mux modes, pull/input/off-mode flags, and helper macros that translate physical pad addresses into padconf offsets.

Important symbols/configuration: `MUX_MODE0..7` define mux selector values; `PULL_ENA`, `PULL_UP`, `INPUT_EN`, `OFF_*`, `WAKEUP_*` are bitmasks for pad configuration words. Convenience composites like `PIN_INPUT_PULLUP` and `PIN_OFF_OUTPUT_HIGH` encode common active/off states. `OMAP_IOPAD_OFFSET()` and family-specific helpers (`OMAP3_CORE1_IOPAD`, `AM33XX_PADCONF`, `OMAP4_IOPAD`, etc.) turn SoC-specific register addresses into DT cells.

Dependencies/integration role: standalone header used directly in OMAP/AM/DM DTS files. The odd-looking helper macros that expand to adjacent tokens are intentional DT-binding helpers for multi-cell pin entries, not normal C-callable functions.

Risks: these macros are highly binding-format-specific; using them in ordinary C would be nonsensical. Address-base constants are SoC-family sensitive, so copying the wrong helper can silently target the wrong pad offset. Active-mode and off-mode flags are bitwise-composable, making invalid but syntactically valid combinations possible.

Study notes: the main split is between mode selection, live electrical settings, off-state settings, and address-to-offset helpers. The named UART RX constants at the end are convenience offsets often used for wakeup pins.

## `sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8dxl.h`
Purpose: i.MX8DXL pad/mux binding table. It assigns numeric pad IDs and exports macros that expand to `<pin_id mux_mode>` pairs for DT pinctrl entries.

Important symbols/configuration: first block defines pin IDs for PCIe, USB, eMMC/USDHC, ENET, SPI, UART, ADC, FlexCAN, SCU/SNVS, QSPI, and pad-voltage control pads (`COMP_CTL_GPIO_*`). The second block maps each physical pad to alternate functions, e.g. `IMX8DXL_ENET0_MDIO_ADMA_I2C3_SDA` or `IMX8DXL_UART1_TX_ADMA_UART1_TX`. Final `_PAD` macros expose voltage-control/compensation pads as mode `0`.

Dependencies/integration role: standalone DT vocabulary for NXP SCFW-based i.MX8DXL pinctrl consumers. DTS authors use these macros inside `fsl,pins`-style arrays; pinctrl drivers interpret the two cells as pad ID plus mux mode.

Risks: this is a generated-style flat mapping with many cross-domain alternates, so copy/paste mistakes are hard to detect. Some names visibly duplicate patterns that deserve caution when auditing, for example early USB TC lines map to I2C and power/OC roles, and many ENET pins double as USDHC/NAND/LCDIF routes. Because the macro expands to two tokens, it is easy to misuse outside the expected DT cell syntax.

Study notes: the naming convention is consistent: `<PAD>_<BLOCK>_<SIGNAL>`. Function groups reveal subsystem overlap: ADMA, LSIO GPIO, CONN/HSIO/SCU/SNVS. The `COMP_CTL_*` entries are not normal muxed IO; they represent pad-voltage/compensation controls.

## `sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8qm.h`
Purpose: equivalent pad/mux binding header for the larger i.MX8QM SoC, with a much broader pin catalog spanning display, camera, audio, storage, networking, PCIe, HSIC, and SCU-controlled pins.

Important symbols/configuration: the header starts with pin IDs `0..268`, then provides `<pin_id mux_mode>` macros. Visible subsystems include SIM, M40/M41 cores, GPT/UART, LVDS/MIPI/HDMI, ESAI/SPDIF/SAI, SPI, ADC/MLB/FlexCAN, USB/SD/eMMC, ENET, QSPI, PCIe, and pad-voltage control. Many pins expose alternate mappings into LSIO GPIO, DMA/UART/I2C, audio, VPU transport-stream, or USB roles.

Dependencies/integration role: standalone DT binding interface for i.MX8QM board descriptions. Like other NXP SCFW headers, it is data-only and meant for `fsl,pins`/pad configuration tables.

Risks: size and density make it error-prone. Some names look mechanically generated and occasionally awkward, e.g. `SCU_DIMX8QMMIC_INT_B`, which may be harmless naming noise but is worth treating as ABI text rather than “fixing.” The same pad often participates in unrelated subsystems, so DTS changes can have cascading routing effects.

Study notes: decode by region rather than line-by-line. The file effectively documents the SoC’s pin-sharing topology; especially important overlap zones are ENET vs UART/VPU, storage vs NAND, and SCU/boot/power-management pins.

## `sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8qxp.h`
Purpose: i.MX8QXP pad/mux binding table, structurally similar to `imx8dxl`/`imx8qm` but tailored to the QXP package and subsystem layout.

Important symbols/configuration: pin IDs cover PCIe, USB3, eMMC/USDHC, ENET0, ESAI/SPDIF, SPI/UART/SAI/FlexCAN/ADC, MIPI DSI, SCU boot/power, CSI camera interface, MIPI CSI, and dual QSPI banks. Macros use the same `<pad_id mux_mode>` expansion scheme. There is heavy function sharing between media blocks, ENET, camera, SPI/I2C, and LSIO GPIOs.

Dependencies/integration role: standalone NXP DT ABI header consumed by board DTS files and the i.MX SCFW pinctrl binding.

Risks: same general generated-table hazards apply. There are visible naming oddities such as `SCU_DIMX8QXPMIC_INT_B` and `SCU_DIMX8QXPMIC_STANDBY`; those should be treated as stable macro spellings. Because QSPI0B pins can alias QSPI1A/KPP functions, storage and keypad-style mux interactions deserve careful review.

Study notes: the structure is highly regular. First block is pad numbering, second block is mux options. Media-heavy overlap is a key theme: CSI pins feed audio/SPI alternatives, and ESAI/SPDIF lines can front ENET1/LCDIF roles.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv1800b.h`
Purpose: Sophgo CV1800B pin ID definitions for DT pinctrl users.

Important symbols/configuration: defines a sparse set of numeric `PIN_*` constants for audio, SD/eMMC-lite, UART0, SPI NOR, I2C, power, SD1, USB detect, Ethernet, MIPI RX lanes, and audio input. IDs are not contiguous, implying they map to vendor pin indices rather than an internal sequential table.

Dependencies/integration role: includes `<dt-bindings/pinctrl/pinctrl-cv18xx.h>` for common `PINMUX` helpers, but this file itself only exports pin IDs. DTS code combines these IDs with mux selectors via the shared helpers.

Risks: sparse numbering means assumptions about adjacency or ranges are unsafe. Because only IDs are present here, the actual legal mux values live elsewhere; using raw numbers without the common helper macros would be brittle.

Study notes: this is a minimal SoC-specific layer over the common CV18xx encoding scheme.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv1812h.h`
Purpose: Sophgo CV1812H pin-position map, using package row/column coordinates instead of small sequential integers.

Important symbols/configuration: `PINPOS(row, col)` encodes a pad as `(((row - 'A' + 1) << 8) + (col - 1))`. Every `PIN_*` macro uses physical package coordinates, covering MIPI TX/RX lanes, camera, VIVO parallel input, USB, Ethernet, audio, SD/eMMC, UART, JTAG, power/control, and I2C.

Dependencies/integration role: includes the common `pinctrl-cv18xx.h` helpers. The coordinate encoding suggests the downstream driver or tooling can derive package-relative identity directly from the macro value.

Risks: coordinate-based IDs are human-friendly for board bring-up but fragile if copied across package variants. The same constant names also appear in `pinctrl-sg2000.h`; cross-SoC reuse works only if the package map is actually identical.

Study notes: unlike `cv1800b`/`sg2002`, this file preserves package geography. That makes schematic cross-reference easier and is likely useful when tracing balls on hardware layouts.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv18xx.h`
Purpose: common pinmux encoding helpers shared by Sophgo CV18xx/SG20xx-family DT headers.

Important symbols/configuration: `PIN_MUX_INVALD` is the sentinel `0xff` used for “no secondary mux”; note the visible typo in the macro name is part of the interface. `PINMUX2(pin, mux, mux2)` packs a 16-bit pin ID plus two 8-bit mux selectors into one 32-bit value. `PINMUX(pin, mux)` is the one-mux convenience wrapper that fills `mux2` with the invalid sentinel.

Dependencies/integration role: this is the shared ABI glue included by `cv1800b`, `cv1812h`, `sg2000`, and `sg2002`. DTS files likely pass these packed integers directly to the driver.

Risks: the misspelling `PIN_MUX_INVALD` should not be “corrected” casually because dependent DTS may already use it. Packing fields into a single integer means bit-width assumptions are fixed; pins above `0xffff` or muxes above `0xff` would overflow the format.

Study notes: this is the only real logic in the CV18xx headers. Everything else is data that feeds these packers.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2000.h`
Purpose: Sophgo SG2000 pin-position map. It is effectively the same package-coordinate style as `cv1812h`.

Important symbols/configuration: reuses `PINPOS(row, col)` and defines the same style of `PIN_*` package-coordinate constants for MIPI, VIVO, USB, Ethernet, camera, audio, SD/eMMC, UART, JTAG, power, and I2C. The visible symbol set is nearly identical to `pinctrl-cv1812h.h`.

Dependencies/integration role: includes the common `pinctrl-cv18xx.h` helpers for mux packing. This file provides the SoC/package-specific pin namespace used in SG2000 DTS files.

Risks: apparent duplication with `cv1812h` suggests shared package pinout, but consumers should not assume interchangeability beyond what board support explicitly uses. As with other coordinate-based headers, a wrong row/column is hard to spot by inspection.

Study notes: compare against `cv1812h` when studying family relationships; the near-identity is itself a useful clue about shared packaging.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2002.h`
Purpose: Sophgo SG2002 pin ID table for a smaller/sparser pin set than SG2000/CV1812H.

Important symbols/configuration: exports numeric `PIN_*` IDs for audio, SD0/SD1, UART0, eMMC, JTAG, I2C, AUX/power, ADC, USB detect, Ethernet, GPIO_RTX, MIPI RX, and a subset of MIPI TX pins. IDs are sparse and omit the coordinate encoding used by SG2000/CV1812H.

Dependencies/integration role: includes `pinctrl-cv18xx.h`, so DT users likely combine these IDs with `PINMUX`/`PINMUX2`. It is another SoC-specific front-end over the same packed mux ABI.

Risks: mixed family conventions can confuse readers: SG2000 uses `PINPOS()`, SG2002 uses raw integers. That means tooling or scripts cannot assume one ID format across all SG/CV headers. Sparse numbering again implies vendor-origin indices.

Study notes: this looks like a reduced-pin-count derivative. Compare symbol coverage against SG2000 to see which interfaces were dropped or compacted.

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2042.h`
Purpose: Sophgo SG2042 pin and mux encoding header for a server-oriented SoC/platform with LPC, PCIe sideband, SPI flash, eMMC/SDIO, RGMII, PWM/fan, multi-UART/I2C/SPI/JTAG, GPIO, boot straps, and test pins.

Important symbols/configuration: unlike the CV18xx common header, this file defines its own simpler `PINMUX(pin, mux)` that packs a 16-bit pin and one 8-bit mux into a 32-bit word. It then enumerates `PIN_*` IDs `0..181` for platform IO, including many non-mobile/server-management signals such as LPC, multiple PCIe reset/wakeup/clkreq lines, mode/boot selects, socket ID pins, and manufacturing test controls.

Dependencies/integration role: standalone header, no shared include. It provides both the pin IDs and the local packing format expected by SG2042 pinctrl DT bindings.

Risks: its `PINMUX` format differs from `pinctrl-cv18xx.h`, so cross-family code must not assume compatible encoding. The file only exposes pin IDs, not named mux-function tables, so mux value semantics must be defined elsewhere; that makes raw mux integers more opaque in DTS. Many pins are strap/test/reset related, so misconfiguration could affect boot or board management.

Study notes: this header marks a distinct binding style within the Sophgo set: one-stage packing plus platform-centric pin inventory rather than camera/mobile-oriented package maps.
