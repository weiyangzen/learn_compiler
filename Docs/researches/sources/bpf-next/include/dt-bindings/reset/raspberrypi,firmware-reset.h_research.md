# Research: sources/bpf-next/include/dt-bindings/reset/raspberrypi,firmware-reset.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/raspberrypi,firmware-reset.h`
Purpose: Tiny firmware-mediated reset binding for Raspberry Pi. Important symbols are `RASPBERRYPI_FIRMWARE_RESET_ID_USB` and `RASPBERRYPI_FIRMWARE_RESET_NUM_IDS`. Dependencies/integration: DT users call into a firmware-backed reset provider rather than an MMIO controller. Risks/study notes: only one exported reset exists; `NUM_IDS` is count metadata, not another reset line.
