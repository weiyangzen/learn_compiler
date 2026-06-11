# Research: sources/bpf-next/drivers/net/usb/Makefile

Source group: `group-002706-ccdae04d2a05`
Grouped report: `Docs/researches/groups/group-002706-ccdae04d2a05_research.md`

## `sources/bpf-next/drivers/net/usb/Makefile`
- Purpose: build mapping from Kconfig symbols to USB net driver objects/modules.
- Important symbols/configuration: single-object mappings like `obj-$(CONFIG_USB_NET_AQC111) += aqc111.o`; multi-object aggregation for ASIX via `asix-y := asix_devices.o asix_common.o ax88172a.o`.
- Dependencies/integration/risk/study notes: integration is straightforward Kbuild wiring, but the ASIX entry is important because `asix.o` is a composite of three implementation files rather than a single translation unit. Study this first when tracing symbol ownership across the ASIX code.
