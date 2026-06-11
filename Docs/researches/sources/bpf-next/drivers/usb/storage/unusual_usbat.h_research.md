# Research: sources/bpf-next/drivers/usb/storage/unusual_usbat.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/unusual_usbat.h`
- Purpose: unusual-device table for USBAT-based devices and writers.
- Important entries: HP CD writers with `init_usbat_cd`, Shuttle/SCM and Sandisk flash devices with `init_usbat_flash`, some `US_FL_SINGLE_LUN`.
- Dependencies: gated by `CONFIG_USB_STORAGE_USBAT{,_MODULE}`.
- Integration role: routes matched hardware to the USBAT-specific initialization and transport expectations.
- Risk/study note: different init hooks within one chip family imply materially different device classes behind the same transport family.
