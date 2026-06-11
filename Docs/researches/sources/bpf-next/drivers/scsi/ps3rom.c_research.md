# Research: sources/bpf-next/drivers/scsi/ps3rom.c

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/ps3rom.c`
- Purpose: SCSI host driver for PS3 optical storage, translating Linux SCSI commands into LV1 storage/ATAPI hypervisor calls with a bounce buffer and async completion IRQ.
- Important symbols/config: `ps3rom_private`, `lv1_atapi_cmnd_block`, `BOUNCE_SIZE`/`PS3ROM_MAX_SECTORS`, `ps3rom_queuecommand_lck`, optimized `READ_10`/`WRITE_10` paths via `lv1_storage_{read,write}`, generic ATAPI path via `ps3rom_atapi_request`, and completion IRQ `ps3rom_interrupt`.
- Dependencies: PS3 LV1 call interface, `ps3stor` helpers, system-bus registration, and SCSI midlayer APIs. The code assumes one device/LUN and uses a hypervisor-owned async tag.
- Integration role: registers a `ps3_system_bus_driver`, creates one `Scsi_Host` per ROM device, and marshals data through `dev->bounce_buf` because firmware interfaces operate on contiguous buffers.
- Risks: only one command may be active (`curr_cmd`, `can_queue = 1`); bounce-buffer size caps transfer size; ATAPI packet length is fixed to 12 bytes; transport failures are often surfaced as generic `DID_ERROR`/`ILLEGAL_REQUEST`, which may limit diagnosability.
- Study notes: follow the split between block I/O fast path and generic ATAPI path; the interrupt handler is the main completion decoder, especially `decode_lv1_status()` and the sense-building path.
