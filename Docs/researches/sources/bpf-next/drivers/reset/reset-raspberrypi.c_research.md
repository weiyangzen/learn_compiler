# Research: sources/bpf-next/drivers/reset/reset-raspberrypi.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-raspberrypi.c`
- Purpose: reset controller that delegates reset to Raspberry Pi firmware, currently only implementing VL805/xHCI reset on Pi 4.
- Key symbols: `rpi_reset_reset()` switches on `RASPBERRYPI_FIRMWARE_RESET_ID_USB`, sends `RPI_FIRMWARE_NOTIFY_XHCI_RESET` with hard-coded PCI address `0x100000`, then sleeps briefly for device startup.
- Dependencies/integration: requires parent firmware node, `devm_rpi_firmware_get()`, DT binding `raspberrypi,firmware-reset`, and reset core; exports one controller with `nr_resets = RASPBERRYPI_FIRMWARE_RESET_NUM_IDS`.
- Risks/study notes: only `.reset` is implemented, not separate assert/deassert; unsupported IDs return `-EINVAL`; driver correctness depends on closed firmware behavior and hard-wired PCI topology assumption.
