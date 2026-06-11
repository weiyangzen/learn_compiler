# Research: sources/bpf-next/include/linux/platform_data/usb-omap.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/usb-omap.h`
Purpose: OMAP USB platform-data header spanning TLL, EHCI, OHCI, USBHS wrapper, and MUSB. Key symbols: `enum usbhs_omap_port_mode`, several platform-data structs for TLL/EHCI/OHCI/USBHS, and `struct omap_musb_board_data` plus `enum musb_interface`. Integration role is legacy board description of per-port PHY/TLL/HSIC mode, reset GPIOs, regulators, and MUSB transceiver behavior. Risks/study: many structs duplicate overlapping fields; ensure which layer owns `port_mode` and reset/regulator arrays.
