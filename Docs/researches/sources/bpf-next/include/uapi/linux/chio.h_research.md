# Research: sources/bpf-next/include/uapi/linux/chio.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/chio.h`
Purpose: ioctl ABI for the SCSI media changer driver. Important symbols: element type constants `CHET_*`, operation structs like `changer_move`, `changer_exchange`, `changer_position`, status structs `changer_element_status`, `changer_get_element`, `changer_set_voltag`, and ioctl numbers `CHIO*`. Dependencies/integration: standalone UAPI consumed by tape/library management tools talking to changer devices; uses `__user` pointers inside status requests. Risks/study notes: many operations use type/unit addressing rather than stable IDs, so userspace must query topology first; volume tags and status flags are fixed-width legacy fields with potential truncation/encoding assumptions.
