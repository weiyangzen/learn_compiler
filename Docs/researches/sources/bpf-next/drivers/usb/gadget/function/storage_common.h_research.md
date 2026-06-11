# Research: sources/bpf-next/drivers/usb/gadget/function/storage_common.h

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/storage_common.h`
- Purpose: common header for gadget mass-storage implementations, defining sense codes, LUN/buffer state, and exported descriptor/helper declarations.
- Important symbols/configuration: logging macros `LDBG`/`LINFO`/etc., SCSI sense-code constants (`SS_*` plus `SK/ASC/ASCQ` extractors), `struct fsg_lun`, `struct fsg_buffhd`, `enum fsg_state`, `enum data_direction`, and descriptor externs for FS/HS/SS bulk endpoints.
- Dependencies: USB storage, SCSI, device, and unaligned-access headers.
- Integration role: shared type/constant contract used by mass-storage gadget implementations and `storage_common.c`.
- Risks: many fields in `struct fsg_lun` and `struct fsg_buffhd` are mutable and concurrency-sensitive, but locking semantics are mostly documented rather than enforced in the header.
- Study notes: `FSG_MAX_LUNS` is derived from the USB bulk max-LUN limit; inquiry string storage is fixed-width and intended to match USB mass-storage/SCSI identification formatting.
