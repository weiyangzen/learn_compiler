# Research: sources/bpf-next/include/linux/platform_data/usb-omap1.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/usb-omap1.h`
Purpose: OMAP1 USB board configuration. Key symbols: `struct omap_usb_config` with host/device/OTG registration bits, extcon, HMC mode, remote-wakeup capability, pin counts per port, child platform-device pointers, and many init/power callbacks. Integration role is classic board-file wiring for OMAP1 USB roles and transceiver setup. Risks/study: port numbering and `pins[]` encoding are compact and easy to misuse.
