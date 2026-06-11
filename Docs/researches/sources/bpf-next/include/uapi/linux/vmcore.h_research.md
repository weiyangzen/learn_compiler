# Research: sources/bpf-next/include/uapi/linux/vmcore.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/vmcore.h`
Purpose: UAPI for vmcore device-dump descriptors and recoverable hardware error categories. Important symbols are `VMCOREDD_NOTE_NAME`, `VMCOREDD_MAX_NAME_BYTES`, `struct vmcoredd_header`, and `enum hwerr_error_type`. Depends on `linux/types.h`; integration role is crash dump note formatting and device-specific dump metadata. Risk/study note: fixed-size name fields imply truncation/formatting constraints for dump producers.
