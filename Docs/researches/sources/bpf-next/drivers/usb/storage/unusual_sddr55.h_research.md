# Research: sources/bpf-next/drivers/usb/storage/unusual_sddr55.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/unusual_sddr55.h`
- Purpose: unusual-device table for SDDR-55 SmartMedia readers.
- Important entries: Datafab/Acomdata/Sandisk IDs using `USB_PR_SDDR55`; one entry sets `US_FL_FIX_INQUIRY`.
- Dependencies: gated by `CONFIG_USB_STORAGE_SDDR55{,_MODULE}`.
- Integration role: dedicated ownership and protocol selection for the SDDR55 path.
- Risk/study note: mixed branding shows the transport is chip-family-based, not vendor-based.
