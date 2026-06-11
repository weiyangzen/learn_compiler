# Research: sources/bpf-next/drivers/accel/qaic/sahara.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/sahara.c`
- Purpose: implements the Qualcomm Sahara boot/download protocol over MHI `QAIC_SAHARA`, supporting firmware image serving and memory-dump retrieval.
- Important symbols/configuration: Sahara command IDs, packet/transfer limits (`SAHARA_PACKET_MAX_SIZE`, `SAHARA_TRANSFER_MAX_SIZE`, `SAHARA_READ_MAX_SIZE`), family-specific firmware image tables (`aic100_image_table`, `aic200_image_table`), `struct sahara_context`, and devcoredump metadata `SAHARA_DUMP_V1_MAGIC`.
- Dependencies: firmware loader, MHI transport, devcoredump, workqueues, and MHI controller name to distinguish AIC100 non-streaming vs AIC200 streaming behavior.
- Integration role: bootstraps device firmware by answering `HELLO`/`READ_DATA`/`END_OF_IMAGE`, and later can switch into memory-debug mode to export device dumps to userspace.
- Risks: protocol parsing is strict and resets on many malformed cases; dump-table sizing is assumed to fit one MTU; streaming vs non-streaming behavior materially changes TX buffer usage; `rocket_ioctl_submit()`-style ignored return pattern is absent here, so failures are mostly visible.
