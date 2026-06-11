# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx35-pinfunc.h

Source group: `group-000686-2cf33872d9b9`
Grouped report: `Docs/researches/groups/group-000686-2cf33872d9b9_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx35-pinfunc.h`
- Purpose: SoC-specific pinmux macro table for i.MX35. Each `MX35_PAD_<pad>__<func>` macro expands to the documented 5-cell tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Important symbols/configuration: The file covers nearly the full pin surface: boot/reset/JTAG pins, EMI/EIM/DRAM/NAND, IPU CSI and display, USB OTG/H2, ESDHC, CSPI1/2, I2C1/2/3, UART1/2/3, CAN, AUDMUX/ESAI/SPDIF, FEC, ATA/PATA, GPIO fallbacks, and ARM/SDMA debug or trace signals.
- Dependencies: These macros are clearly intended for preprocessed DTS/DTSI sources under `arch/arm/boot/dts`; the tuple fields encode IOMUX register offsets plus optional input-select daisy registers.
- Integration role: Board pinctrl entries can select one macro per physical pad/function pairing, with `input_reg` and `input_val` providing the input-route selection when a peripheral input is multiplexed across multiple pads.
- Risks: This header has heavy subsystem overlap, especially among display/camera, storage, USB, trace, and GPIO uses. A wrong macro can select the right mux mode but the wrong daisy input. Several pads also use `0x000` in mux/conf fields, indicating fixed or nonstandard cases that should not be treated like ordinary configurable GPIO pads.
- Study notes: Read by subsystem, not linearly. Repeated GPIO or peripheral names across different pads usually mean alternate routing options, and the last tuple field is the key disambiguator.
