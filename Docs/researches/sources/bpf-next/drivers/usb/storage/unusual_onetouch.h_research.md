# Research: sources/bpf-next/drivers/usb/storage/unusual_onetouch.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/unusual_onetouch.h`
- Purpose: unusual-device table for Maxtor OneTouch button support.
- Important entries: `0x0d49:0x7000` and `0x7010`, both using `onetouch_connect_input`.
- Dependencies: gated by `CONFIG_USB_STORAGE_ONETOUCH{,_MODULE}`.
- Integration role: attaches the Maxtor-specific input/button extension during device initialization.
- Risk/study note: this is an extension hook rather than transport override, so matching affects extra peripheral functionality in addition to storage.
