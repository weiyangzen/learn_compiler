# Research: sources/bpf-next/include/linux/usb/musb.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/musb.h`
- Purpose: platform and FIFO configuration interface for the Mentor/Inventra MUSB dual-role controller.
- Important symbols: `enum musb_mode`, FIFO style/buffer mode enums, `struct musb_fifo_cfg`, `struct musb_hdrc_config`, `struct musb_hdrc_platform_data`, `musb_mailbox()`, and TUSB6010 clock constants.
- Dependencies/integration: board code provides FIFO topology, VBUS/power hooks, clock name, and platform ops; core driver uses these to configure host/peripheral/OTG behavior.
- Risks/study notes: endpoint FIFO sizing/layout is hardware-critical; some fields are deprecated (`dyn_fifo`), some only apply to host/OTG or external VBUS, and the config stub for `musb_mailbox()` hides missing `CONFIG_USB_MUSB_HDRC`.
