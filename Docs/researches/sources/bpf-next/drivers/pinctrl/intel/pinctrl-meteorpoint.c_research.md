# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-meteorpoint.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-meteorpoint.c`
Purpose: Meteor Point-S PCH descriptor for the common Intel core.

Important symbols/configuration: `MTP_*` offsets; `mtps_pins[]` spans 339 pads with five communities and mixed real/virtual groups (`vGPIO`, `DIR_ESPI`, `JTAG_CPU`, `SPI0`); explicit GPP tables assign large, sparse GPIO bases. Integration role: ACPI HID `INTC1084`, probed via `intel_pinctrl_probe_by_hid`. Dependencies: standard Intel community/GPP infrastructure and PM ops. Risks/study notes: many vGPIO and spare signals are firmware/platform-facing rather than user-facing GPIOs, so GPIO availability is intentionally not equivalent to “all pads.” Naming shows multiple clock loopback pads and duplicated protocol domains, which are easy places for board-description mismatches.
