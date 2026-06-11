# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-a1-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-a1-reset.h`
Purpose: Meson A1 top-level reset IDs grouped by register bank. Important symbols: PSRAM, pad/temp/audio/I2C/USB/RSA/DMC/GIC/UART/ROM/SPIFC and more across `RESET0` and `RESET1`; `RESET2` is currently empty. Dependencies: none. Integration: DTS reset consumers use these IDs with the A1 reset controller. Risks/study: explicit holes and commented ranges imply hardware-reserved slots that should not be collapsed.
