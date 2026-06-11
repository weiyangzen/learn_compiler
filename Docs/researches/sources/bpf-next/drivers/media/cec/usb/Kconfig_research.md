# Research: sources/bpf-next/drivers/media/cec/usb/Kconfig

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/usb/Kconfig`
- Purpose: top-level Kconfig dispatcher for USB CEC drivers.
- Important symbols/config: only active if `USB_SUPPORT && TTY`; sources Kconfig fragments for Extron, Pulse-Eight, and RainShadow.
- Integration role: gating reflects that all listed devices are serial/USB-ACM style adapters.
