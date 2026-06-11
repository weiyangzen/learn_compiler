## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx35-pinfunc.h`
- Purpose: SoC-specific pinmux macro table for i.MX35. Each `MX35_PAD_<pad>__<func>` macro expands to the documented 5-cell tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Important symbols/configuration: The file covers nearly the full pin surface: boot/reset/JTAG pins, EMI/EIM/DRAM/NAND, IPU CSI and display, USB OTG/H2, ESDHC, CSPI1/2, I2C1/2/3, UART1/2/3, CAN, AUDMUX/ESAI/SPDIF, FEC, ATA/PATA, GPIO fallbacks, and ARM/SDMA debug or trace signals.
- Dependencies: These macros are clearly intended for preprocessed DTS/DTSI sources under `arch/arm/boot/dts`; the tuple fields encode IOMUX register offsets plus optional input-select daisy registers.
- Integration role: Board pinctrl entries can select one macro per physical pad/function pairing, with `input_reg` and `input_val` providing the input-route selection when a peripheral input is multiplexed across multiple pads.
- Risks: This header has heavy subsystem overlap, especially among display/camera, storage, USB, trace, and GPIO uses. A wrong macro can select the right mux mode but the wrong daisy input. Several pads also use `0x000` in mux/conf fields, indicating fixed or nonstandard cases that should not be treated like ordinary configurable GPIO pads.
- Study notes: Read by subsystem, not linearly. Repeated GPIO or peripheral names across different pads usually mean alternate routing options, and the last tuple field is the key disambiguator.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx50-pinfunc.h`
- Purpose: i.MX50 pin-function map in the same tuple format, exported as `MX50_PAD_*` macros for DTS-side pinctrl definitions.
- Important symbols/configuration: Strong emphasis on i.MX50 display blocks: `ELCDIF_*` and especially `EPDC_*` appear throughout, alongside EIM/WEIM, ESDHC1-4, ECSPI1/2, keypad, UART1-5, I2C1-3, FEC, SSI/AUDMUX, PWM, and many USBPHY/SDMA/CTI debug or observe signals.
- Dependencies: Same pattern as other i.MX pinfunc headers: register offsets, mux mode, and optional input-select/daisy settings are encoded directly in each macro for device-tree use.
- Integration role: This file is the mux vocabulary for boards choosing between LCD-style display, e-paper controller, external memory, removable storage, and debug/test routing on the same physical pins.
- Risks: EPDC and ELCDIF compete for many pads, so display configuration is highly mutually exclusive. The file also contains some literals worth auditing carefully: several right-hand signal names use `EPCD_*` spellings inside `EPDC_*` entries, and `MX50_PAD_EPDC_GDRL__EIM_WEIM_D_19` carries a different mux offset (`0x1f8`) than the sibling `EPDC_GDRL` entries (`0x1fc`).
- Study notes: Treat USBPHY status/dataout and SDMA debug alternates as test/bring-up oriented unless the board explicitly uses them. The EPDC block is dense enough that grouping pads by controller signal family is more useful than reading by address order.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx51-pinfunc.h`
- Purpose: i.MX51 pad-function definitions, again as `MX51_PAD_<pad>__<func>` tuples for device-tree pinmux selection.
- Important symbols/configuration: The visible map spans EIM, NAND/PATA, USBH1/H2/H3 and OTG, CSI1/CSI2, DI/DISP paths, FEC, SDHC/SD lines, UART1-3, ECSPI/CSPI, I2C1/2, keypad, AUD3/4/5/6, OWIRE, and many boot/PLL-bypass strap functions.
- Dependencies: Consumers need the tuple semantics in the header comment; nonzero `input_reg`/`input_val` pairs are the daisy-chain selectors for inputs like UART, I2C, ECSPI, FEC, and display wait lines.
- Integration role: This file is central to board bring-up because it multiplexes major external interfaces across the same pins: storage, Ethernet, USB host/device, camera, and display all intersect here.
- Risks: The header is not strictly ordered by pad or subsystem; some `EIM_DA*` definitions are interleaved into SD blocks and some entries use `conf_reg` `0x000`, so tooling should not assume monotonic layout. A number of pins double as boot-source, oscillator, or PLL-bypass straps, which makes incorrect reuse higher risk than ordinary GPIO repurposing.
- Study notes: For review, start with contested domains: NAND/PATA versus SDHC/USB/FEC, then display/camera, then serial/audio. The mux mode alone is not enough; the daisy selection fields matter for functional inputs.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx53-pinfunc.h`
- Purpose: i.MX53 pinmux definition header, exporting `MX53_PAD_*` tuple macros for DTS pinctrl configuration.
- Important symbols/configuration: The file is broad and very mixed: keypad, DI/DISP/CSI IPU paths, EIM/WEIM, NAND, PATA, ECSPI1/2 and legacy CSPI, FEC, ESAI/AUDMUX, ESDHC, LVDS outputs, USB host/OTG/USBPHY status lines, and many debug/security/test functions.
- Dependencies: Same tuple contract as the other files. Many entries include explicit input-select registers for UART, I2C, ECSPI, FEC, audio, and USB overcurrent/power routing.
- Integration role: This header is the SoC pin-routing catalog for boards balancing display/camera, memory bus, Ethernet, ATA/NAND, removable storage, and serial/audio peripherals on overlapping pads.
- Risks: A large share of alternates are bring-up or strap signals rather than normal peripherals: `SRC_BT_CFG*`, `SCC_*`, `RTIC_*`, `SATA_PHY_*`, `USBPHY*_VSTATUS`, `USBPHY*_DATAOUT`, and `EMI_EMI_DEBUG_*`. Also, `MX53_PAD_EIM_D26` and `MX53_PAD_EIM_D27` each expose both `UART2_RXD_MUX` and `UART2_TXD_MUX` labels on the same tuple/mux value, which is notable enough to verify before relying on automated interpretation.
- Study notes: The IPU and WEIM regions are the most multiplexed. LVDS pads are a special case here: they use `conf_reg` `0x000` and only expose LVDS/GPIO choices, so they do not follow the richer alternate-function pattern of the rest of the header.
