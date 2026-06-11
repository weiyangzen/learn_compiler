# Research: sources/bpf-next/include/dt-bindings/power/raspberrypi-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/raspberrypi-power.h`
Purpose: Raspberry Pi firmware power-domain IDs. Important symbols: many firmware-managed peripherals from I2C and video scaler through VPU/HDMI/USB/JPEG/H264/V3D/camera/display blocks plus `ARM`, and `RPI_POWER_DOMAIN_COUNT`. Dependencies: none. Integration: DTS uses these indices against the firmware power-domain provider. Risks/study: comment notes IDs are “firmware interface indices minus one,” which is the key ABI rule.
