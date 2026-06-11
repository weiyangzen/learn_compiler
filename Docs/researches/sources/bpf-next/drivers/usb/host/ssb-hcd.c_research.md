# Research: sources/bpf-next/drivers/usb/host/ssb-hcd.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/ssb-hcd.c`
SSB bus glue for Broadcom USB cores that enables the Sonics core, applies chip-specific workarounds (`ssb_hcd_5354wa`, `ssb_hcd_usb20wa`), and instantiates child `ohci-platform`/`ehci-platform` devices from SSB address-match and IRQ metadata. `struct ssb_hcd_device` stores created children and `enable_flags`; `ssb_hcd_probe/remove/suspend/resume` manage SSB power state while delegating real USB work to OHCI/EHCI platform drivers. Risks/study points: embedded-chip filtering is narrow, magic register writes are hardware-specific, USB2 uses a hard-coded EHCI offset of `0x800`, and failure handling must keep child-platform lifecycle synchronized with SSB core enable/disable.
