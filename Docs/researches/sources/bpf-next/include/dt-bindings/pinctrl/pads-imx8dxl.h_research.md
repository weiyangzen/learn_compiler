# Research: sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8dxl.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8dxl.h`
Purpose: i.MX8DXL pad/mux binding table. It assigns numeric pad IDs and exports macros that expand to `<pin_id mux_mode>` pairs for DT pinctrl entries.

Important symbols/configuration: first block defines pin IDs for PCIe, USB, eMMC/USDHC, ENET, SPI, UART, ADC, FlexCAN, SCU/SNVS, QSPI, and pad-voltage control pads (`COMP_CTL_GPIO_*`). The second block maps each physical pad to alternate functions, e.g. `IMX8DXL_ENET0_MDIO_ADMA_I2C3_SDA` or `IMX8DXL_UART1_TX_ADMA_UART1_TX`. Final `_PAD` macros expose voltage-control/compensation pads as mode `0`.

Dependencies/integration role: standalone DT vocabulary for NXP SCFW-based i.MX8DXL pinctrl consumers. DTS authors use these macros inside `fsl,pins`-style arrays; pinctrl drivers interpret the two cells as pad ID plus mux mode.

Risks: this is a generated-style flat mapping with many cross-domain alternates, so copy/paste mistakes are hard to detect. Some names visibly duplicate patterns that deserve caution when auditing, for example early USB TC lines map to I2C and power/OC roles, and many ENET pins double as USDHC/NAND/LCDIF routes. Because the macro expands to two tokens, it is easy to misuse outside the expected DT cell syntax.

Study notes: the naming convention is consistent: `<PAD>_<BLOCK>_<SIGNAL>`. Function groups reveal subsystem overlap: ADMA, LSIO GPIO, CONN/HSIO/SCU/SNVS. The `COMP_CTL_*` entries are not normal muxed IO; they represent pad-voltage/compensation controls.
