# Research: sources/bpf-next/drivers/usb/atm/Makefile

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/atm/Makefile`
- Purpose: build map for USB ATM drivers and shared core.
- Important symbols/config: `cxacru.o`, `speedtch.o`, `ueagle-atm.o`, `usbatm.o`, `xusbatm.o`.
- Dependencies/integration: `usbatm.o` is built whenever `CONFIG_USB_ATM` is enabled; modem-specific objects depend on their individual symbols and link against the shared `usbatm` core APIs.
- Risks/study notes: the core/module layering is explicit here: protocol-specific drivers are thin wrappers over `usbatm` plus hardware-specific firmware/control logic.
