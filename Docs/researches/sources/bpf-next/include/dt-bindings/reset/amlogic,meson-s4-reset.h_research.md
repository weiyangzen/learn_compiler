# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-s4-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-s4-reset.h`
Purpose: Meson S4 reset-line IDs grouped by banks. Important symbols: USB, HDMI/video pipeline, audio/MALI/DDR/DOS, IR/SPICC/RSA/SPIFC/SARADC, UART/I2C/SD/eMMC, and bridge/pipeline/NIC resets. Dependencies: none. Integration: DTS uses these IDs with the S4 reset controller. Risks/study: later bank contains several bridge/pipeline resets, so not all IDs correspond to standalone IP blocks.
