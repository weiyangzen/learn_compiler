# Research: sources/bpf-next/drivers/accel/qaic/qaic_control.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_control.c`
- Purpose: implements the QAIC control-plane protocol over the MHI `QAIC_CONTROL` channel, including user `QAIC_MANAGE` ioctl marshalling, wire-format encode/decode, CRC handling, DBC activation/deactivation, and chunked DMA-transfer setup.
- Important symbols/configuration: `MANAGE_MAGIC_NUMBER`, `QAIC_MANAGE_WIRE_MSG_LENGTH`, `QAIC_WRAPPER_MAX_SIZE`, `control_resp_timeout_s`, wire structs (`wire_msg_hdr`, `wire_trans_*`), per-request state (`ioctl_resources`, `dma_xfer`, `xfer_queue_elem`), and CRC hooks (`gen_crc`, `valid_crc`, stub variants).
- Dependencies: heavy coupling to `qaic_data.c` helpers (`enable_dbc`, `disable_dbc`, `release_dbc`, queue element sizes), DRM ioctl entrypoints, MHI queueing APIs, DMA mapping, GUP/scatterlist APIs, and device state/locks in `struct qaic_device`.
- Integration role: translates UAPI management transactions into device wire messages, tracks sequence-numbered control responses, persists activated DBC queue buffers into `qdev->dbc[]`, and sends cleanup/terminate messages on file close.
- Risks: complex lifetime rules around `wrapper_msg`/`wrapper_list` refs, mixed mutex/spinlock/completion flow, partial DMA continuation state (`dma_chunk_id`, `trans_hdr`) across retries, and careful validation needed for user-controlled lengths and GUP-backed DMA.
