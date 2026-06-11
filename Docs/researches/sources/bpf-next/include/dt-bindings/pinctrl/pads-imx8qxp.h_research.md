# Research: sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8qxp.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8qxp.h`
Purpose: i.MX8QXP pad/mux binding table, structurally similar to `imx8dxl`/`imx8qm` but tailored to the QXP package and subsystem layout.

Important symbols/configuration: pin IDs cover PCIe, USB3, eMMC/USDHC, ENET0, ESAI/SPDIF, SPI/UART/SAI/FlexCAN/ADC, MIPI DSI, SCU boot/power, CSI camera interface, MIPI CSI, and dual QSPI banks. Macros use the same `<pad_id mux_mode>` expansion scheme. There is heavy function sharing between media blocks, ENET, camera, SPI/I2C, and LSIO GPIOs.

Dependencies/integration role: standalone NXP DT ABI header consumed by board DTS files and the i.MX SCFW pinctrl binding.

Risks: same general generated-table hazards apply. There are visible naming oddities such as `SCU_DIMX8QXPMIC_INT_B` and `SCU_DIMX8QXPMIC_STANDBY`; those should be treated as stable macro spellings. Because QSPI0B pins can alias QSPI1A/KPP functions, storage and keypad-style mux interactions deserve careful review.

Study notes: the structure is highly regular. First block is pad numbering, second block is mux options. Media-heavy overlap is a key theme: CSI pins feed audio/SPI alternatives, and ESAI/SPDIF lines can front ENET1/LCDIF roles.
