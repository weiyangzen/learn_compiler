# Research: sources/bpf-next/drivers/s390/scsi/zfcp_fsf.h

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_fsf.h`
- Purpose: declares the FSF protocol contract between zfcp and the adapter: command IDs, status/protocol/status-qualifier codes, feature flags, packed QTCB layouts, status-read payloads, and the `zfcp_fsf_ct_els` helper wrapper.
- Important symbols/configuration: FSF command constants (`OPEN_PORT`, `OPEN_LUN`, `SEND_ELS`, `EXCHANGE_CONFIG_DATA`, etc.), protocol statuses (`FSF_PROT_*`), FSF statuses (`FSF_GOOD`, `FSF_PORT_BOXED`, `FSF_SECURITY_ERROR`, etc.), feature bits, and wire-struct sizes like `FSF_FCP_CMND_SIZE`, `FSF_FCP_RSP_SIZE`, `FSF_QTCB_LOG_SIZE`.
- Important structs: `fsf_qtcb_prefix`, `fsf_qtcb_header`, `fsf_qtcb_bottom_{io,support,config,port}`, and full `struct fsf_qtcb` define the packed command/response buffer layout; `fsf_status_read_buffer` models unsolicited status delivery; `zfcp_blk_drv_data` is the block-layer tracing payload.
- Dependencies: uses `<scsi/libfc.h>` and SCSI/FC types; included by nearly every other file in this subset.
- Integration role: this is the binary interface description that makes the rest of the driver meaningful; `zfcp_fsf.c` serializes/deserializes these layouts, `zfcp_diag.h` caches slices of them, and trace structures in `zfcp_dbf.h` embed some of them directly.
- Risks: everything is packed and hardware-facing, so field order/size is effectively ABI; misinterpreting endian conversion or status-qualifier meaning would cascade widely; feature-bit aliasing is visible here as well (`MEASUREMENT_DATA` and `REQUEST_SFP_DATA` both `0x00000200`).
- Study notes: reading this header side-by-side with `zfcp_fsf.c` is the fastest way to map each FSF handler to the exact part of the QTCB it consumes or produces.
