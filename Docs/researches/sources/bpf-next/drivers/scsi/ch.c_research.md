# Research: sources/bpf-next/drivers/scsi/ch.c

Source group: `group-003191-9bb44fbe00ad`
Grouped report: `Docs/researches/groups/group-003191-9bb44fbe00ad_research.md`

## `sources/bpf-next/drivers/scsi/ch.c`
- Purpose: userspace-facing SCSI media changer driver exposing changer devices as a character device with `chio` ioctls.
- Important symbols: module params (`init`, `timeout_move`, `timeout_init`, `verbose`, `debug`, `dt_id[]`, vendor-specific slot arrays) shape runtime behavior; `scsi_changer` stores device topology and DT-element mappings; `ch_do_scsi()` is the common SCSI command executor with limited retry/sense translation; `ch_readconfig()` parses MODE SENSE page `0x1d`; `ch_position`, `ch_move`, `ch_exchange`, `ch_set_voltag`, `ch_gstatus`, and the large `ch_ioctl()` switch implement the ABI; `ch_probe()`/`ch_remove()` bind to `TYPE_MEDIUM_CHANGER`.
- Dependencies: SCSI core/eh/ioctl helpers, the changer userspace ABI in `<linux/chio.h>`, IDR, character-device registration, and a sysfs class (`scsi_changer`).
- Integration role: bridges low-level changer commands like READ ELEMENT STATUS / MOVE MEDIUM into stable ioctl operations on `/dev` nodes created with major `SCSI_CHANGER_MAJOR`.
- Risks: protocol parsing is offset-heavy and buffer-size-fixed (many 256/512-byte temporary buffers); sense-to-errno translation is partial and defaults to `-EIO`; `ch_gstatus()` performs two element-status reads per slot on success, so large changers can be slow; open/remove races are handled with `idr` + `kref` + `mutex`, but lifetime reasoning is nontrivial.
- Study notes: start with `ch_readconfig()` to understand address spaces (`firsts[]`/`counts[]`), then read the ioctl handlers, since most logic is just translating ABI structs into SCSI command blocks.
