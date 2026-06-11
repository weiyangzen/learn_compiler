# Research: sources/bpf-next/include/linux/usb/g_hid.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/g_hid.h`
Purpose: descriptor structure for HID gadget functions. Important symbol is `struct hidg_func_descriptor`, carrying subclass, protocol, report length, report descriptor length, and flexible-array report descriptor bytes. Integration role is passing HID function configuration/descriptor content into the gadget HID implementation. Risk: flexible-array sizing must match `report_desc_length`, since the C struct itself does not enforce allocation correctness.
