# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-axg-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-axg-reset.h`
Purpose: Meson AXG reset-line IDs grouped by `RESET0`..`RESET7`. Important symbols: HIU/PCIe/DDR/VIU/VENC/GIC/USB/ETH/MMC/audio/MIPI/I2C/UART/SPI and USB DDR pipeline resets. Dependencies: none. Integration: DTS reset-controller consumers pass these IDs to the AXG reset provider. Risks/study: explicit sparse ranges show direct register-bit mapping.
