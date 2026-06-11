# Research: sources/bpf-next/include/linux/usb/ohci_pdriver.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/ohci_pdriver.h`
- Purpose: generic OHCI platform-data definition for non-PCI OHCI controllers.
- Important symbols: `struct usb_ohci_pdata` with endianness quirks, port count, and power management hooks.
- Dependencies/integration: platform drivers pass this into generic OHCI code to activate hardware-specific workarounds and power sequencing.
- Risks/study notes: the comments make clear these are mostly workaround toggles; incorrect endianness or `no_big_frame_no` settings would break register/descriptor interpretation badly.
