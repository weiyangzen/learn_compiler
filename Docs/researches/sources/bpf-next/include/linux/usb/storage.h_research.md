# Research: sources/bpf-next/include/linux/usb/storage.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/storage.h`
- Purpose: USB Mass Storage class/protocol constants and bulk-only transport wire structs.
- Important symbols: subclass/protocol codes, `struct bulk_cb_wrap`, `struct bulk_cs_wrap`, BOT signatures/status codes, reset/get-max-lun requests, and `US_BULK_MAX_LUN_LIMIT`.
- Dependencies/integration: shared by storage-class drivers implementing BOT/UAS or vendor-specific transport dispatch.
- Risks/study notes: BOT structures are exact on-wire layouts; `Lun` is only 4 bits meaningful despite being a byte field, and signatures/status must be validated strictly.
