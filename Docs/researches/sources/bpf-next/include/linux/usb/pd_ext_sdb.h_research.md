# Research: sources/bpf-next/include/linux/usb/pd_ext_sdb.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/pd_ext_sdb.h`
- Purpose: definitions for the PD Status Data Block extended message.
- Important symbols: `enum usb_pd_ext_sdb_fields` field indices and event flag bits like `USB_PD_EXT_SDB_EVENT_OCP`.
- Dependencies/integration: complements PD extended-message parsing.
- Risks/study notes: fields are index-based, not bit offsets into a packed struct, so correct use depends on how the payload is marshaled elsewhere.
