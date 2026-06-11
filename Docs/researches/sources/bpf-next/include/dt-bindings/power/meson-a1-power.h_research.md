# Research: sources/bpf-next/include/dt-bindings/power/meson-a1-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/meson-a1-power.h`
Purpose: Meson A1 power-domain IDs. Important symbols: DSPA/B, UART, DMC, I2C, PSRAM, audio blocks, OTP, DMA, SD/eMMC, RAMA/B, IR, SPI controllers, USB, NIC, PDMIN, RSA, and `PWRC_MAX_ID`. Dependencies: none. Integration: DTS uses these IDs with the A1 power controller. Risks/study: numbering starts at 8, implying hardware bit positions rather than dense logical indices; `PWRC_MAX_ID` marks range end.
