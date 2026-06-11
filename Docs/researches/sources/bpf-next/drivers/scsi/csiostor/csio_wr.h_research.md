# Research: sources/bpf-next/drivers/scsi/csiostor/csio_wr.h

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_wr.h`
Purpose: type/macro definitions for Chelsio work-request queues, SGE parameters, and generic I/O request objects.

Important symbols/configuration:
- Firmware-facing constants for queue context fields and response types.
- `struct csio_iq_params` / `struct csio_eq_params` model FW mailbox payloads for IQ/EQ setup.
- `struct csio_ioreq` is the generic request object shared by the SCSI layer; it embeds the state machine, DMA response buffer, callback, scratch fields, DDP metadata, and completion object.
- Queue metadata types: `struct csio_q`, `struct csio_iqwr_footer`, `struct csio_fl_dma_buf`, `struct csio_wrm`, `struct csio_sge`.
- Extensive accessor macros like `csio_q_iqid`, `csio_q_eqid`, `csio_q_eq_wrap`.

Dependencies:
- Internal `csio_defs.h`, firmware headers `t4fw_api.h` and `t4fw_api_stor.h`.

Integration role:
- Shared ABI between queue-management code and upper modules that submit or consume WRs.
- Encodes how software queue state maps onto firmware queue context and DMA memory.

Risks:
- Macro-heavy accessors improve brevity but hide types and make misuse easier.
- `struct csio_ioreq`’s scratch fields and callback contract are central and lightly guarded.

Study notes:
- `struct csio_ioreq` is the bridge object to track across files.
- `csio_wr_status()` is the generic way upper layers decode completion status from returned WRs.
