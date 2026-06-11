# Research: sources/bpf-next/drivers/usb/storage/unusual_cypress.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/unusual_cypress.h`
- Purpose: unusual-device table for Cypress ATA bridge variants with ATACB handling.
- Important entries: Cypress `6830`/`6831` plus a Super Top bridge, all forcing `USB_SC_CYP_ATACB`.
- Dependencies: gated by `CONFIG_USB_STORAGE_CYPRESS_ATACB{,_MODULE}` and the includer macro contract.
- Integration role: excludes these devices from generic usb-storage matching and feeds the proper subclass/protocol into generated tables.
- Risk/study note: these entries override device-reported behavior; wrong revision ranges would steer devices to the wrong transport path.
