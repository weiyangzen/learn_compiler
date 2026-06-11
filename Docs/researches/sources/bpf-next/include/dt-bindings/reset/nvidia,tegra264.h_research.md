# Research: sources/bpf-next/include/dt-bindings/reset/nvidia,tegra264.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/nvidia,tegra264.h`
Purpose: Flat reset ID list for many Tegra264 engines and peripherals. Important symbols cover I2C/SPI/UART, Ethernet MAC/PCS/MACSEC, storage, camera/ISP, MPHY/UFS, and DSP/APE groups. Dependencies/integration: used as a single DT-facing reset namespace for the Tegra264 controller. Risks/study notes: no count macro is provided; numbering is contiguous enough for table-driven code, but additions must preserve existing IDs.
