# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx50-pinfunc.h

Source group: `group-000686-2cf33872d9b9`
Grouped report: `Docs/researches/groups/group-000686-2cf33872d9b9_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx50-pinfunc.h`
- Purpose: i.MX50 pin-function map in the same tuple format, exported as `MX50_PAD_*` macros for DTS-side pinctrl definitions.
- Important symbols/configuration: Strong emphasis on i.MX50 display blocks: `ELCDIF_*` and especially `EPDC_*` appear throughout, alongside EIM/WEIM, ESDHC1-4, ECSPI1/2, keypad, UART1-5, I2C1-3, FEC, SSI/AUDMUX, PWM, and many USBPHY/SDMA/CTI debug or observe signals.
- Dependencies: Same pattern as other i.MX pinfunc headers: register offsets, mux mode, and optional input-select/daisy settings are encoded directly in each macro for device-tree use.
- Integration role: This file is the mux vocabulary for boards choosing between LCD-style display, e-paper controller, external memory, removable storage, and debug/test routing on the same physical pins.
- Risks: EPDC and ELCDIF compete for many pads, so display configuration is highly mutually exclusive. The file also contains some literals worth auditing carefully: several right-hand signal names use `EPCD_*` spellings inside `EPDC_*` entries, and `MX50_PAD_EPDC_GDRL__EIM_WEIM_D_19` carries a different mux offset (`0x1f8`) than the sibling `EPDC_GDRL` entries (`0x1fc`).
- Study notes: Treat USBPHY status/dataout and SDMA debug alternates as test/bring-up oriented unless the board explicitly uses them. The EPDC block is dense enough that grouping pads by controller signal family is more useful than reading by address order.
