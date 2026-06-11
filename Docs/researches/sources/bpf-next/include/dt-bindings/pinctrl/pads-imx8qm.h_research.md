# Research: sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8qm.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pads-imx8qm.h`
Purpose: equivalent pad/mux binding header for the larger i.MX8QM SoC, with a much broader pin catalog spanning display, camera, audio, storage, networking, PCIe, HSIC, and SCU-controlled pins.

Important symbols/configuration: the header starts with pin IDs `0..268`, then provides `<pin_id mux_mode>` macros. Visible subsystems include SIM, M40/M41 cores, GPT/UART, LVDS/MIPI/HDMI, ESAI/SPDIF/SAI, SPI, ADC/MLB/FlexCAN, USB/SD/eMMC, ENET, QSPI, PCIe, and pad-voltage control. Many pins expose alternate mappings into LSIO GPIO, DMA/UART/I2C, audio, VPU transport-stream, or USB roles.

Dependencies/integration role: standalone DT binding interface for i.MX8QM board descriptions. Like other NXP SCFW headers, it is data-only and meant for `fsl,pins`/pad configuration tables.

Risks: size and density make it error-prone. Some names look mechanically generated and occasionally awkward, e.g. `SCU_DIMX8QMMIC_INT_B`, which may be harmless naming noise but is worth treating as ABI text rather than “fixing.” The same pad often participates in unrelated subsystems, so DTS changes can have cascading routing effects.

Study notes: decode by region rather than line-by-line. The file effectively documents the SoC’s pin-sharing topology; especially important overlap zones are ENET vs UART/VPU, storage vs NAND, and SCU/boot/power-management pins.
