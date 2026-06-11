# Research: sources/bpf-next/drivers/usb/gadget/legacy/Makefile

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/Makefile`
- Purpose: maps legacy gadget Kconfig symbols to composite driver objects.
- Important symbols/config: `g_webcam-y := webcam.o`; `obj-$(CONFIG_USB_G_WEBCAM) += g_webcam.o`; include paths pull headers from `drivers/usb/gadget/`, `udc/`, and `function/`.
- Dependencies/integration: ties the legacy gadget frontends to the shared function implementations at build time.
- Risks: none beyond normal Kbuild wiring; object naming matters because many modules build from a single `.o`.
- Study notes: the Makefile shows which legacy drivers are standalone frontends versus function-library code living elsewhere.
