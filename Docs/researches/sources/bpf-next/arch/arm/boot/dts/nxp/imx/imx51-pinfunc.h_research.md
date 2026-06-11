# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx51-pinfunc.h

Source group: `group-000686-2cf33872d9b9`
Grouped report: `Docs/researches/groups/group-000686-2cf33872d9b9_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx51-pinfunc.h`
- Purpose: i.MX51 pad-function definitions, again as `MX51_PAD_<pad>__<func>` tuples for device-tree pinmux selection.
- Important symbols/configuration: The visible map spans EIM, NAND/PATA, USBH1/H2/H3 and OTG, CSI1/CSI2, DI/DISP paths, FEC, SDHC/SD lines, UART1-3, ECSPI/CSPI, I2C1/2, keypad, AUD3/4/5/6, OWIRE, and many boot/PLL-bypass strap functions.
- Dependencies: Consumers need the tuple semantics in the header comment; nonzero `input_reg`/`input_val` pairs are the daisy-chain selectors for inputs like UART, I2C, ECSPI, FEC, and display wait lines.
- Integration role: This file is central to board bring-up because it multiplexes major external interfaces across the same pins: storage, Ethernet, USB host/device, camera, and display all intersect here.
- Risks: The header is not strictly ordered by pad or subsystem; some `EIM_DA*` definitions are interleaved into SD blocks and some entries use `conf_reg` `0x000`, so tooling should not assume monotonic layout. A number of pins double as boot-source, oscillator, or PLL-bypass straps, which makes incorrect reuse higher risk than ordinary GPIO repurposing.
- Study notes: For review, start with contested domains: NAND/PATA versus SDHC/USB/FEC, then display/camera, then serial/audio. The mux mode alone is not enough; the daisy selection fields matter for functional inputs.
