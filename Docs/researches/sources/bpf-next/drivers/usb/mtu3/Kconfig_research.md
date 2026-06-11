# Research: sources/bpf-next/drivers/usb/mtu3/Kconfig

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/Kconfig`
- Purpose: configuration for the MediaTek MTU3 dual-role USB controller driver and its mode variants.
- Important symbols/configuration: `config USB_MTU3` gates the driver; choice block selects `HOST`, `GADGET`, or `DUAL_ROLE`; `USB_MTU3_DUAL_ROLE` selects `USB_ROLE_SWITCH`; `USB_MTU3_DEBUG` enables `DEBUG` logging.
- Dependencies/integration: depends on MediaTek or `COMPILE_TEST`, requires USB and/or gadget support depending on mode, and optionally integrates with EXTCON.
- Risks/study notes: mode choice changes compiled feature set materially; host-only and gadget-only help text explicitly warns about regressing the opposite role.
