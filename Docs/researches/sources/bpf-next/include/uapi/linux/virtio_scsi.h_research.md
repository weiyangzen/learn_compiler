# Research: sources/bpf-next/include/uapi/linux/virtio_scsi.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_scsi.h`
Purpose: virtio-scsi request/response/config/event ABI. Important symbols include request/response structs for SCSI commands and PI variants, TMF/AN control requests, `virtio_scsi_event`, `virtio_scsi_config`, feature bits, response codes, TMF subtypes, and async event reasons. Depends on `linux/virtio_types.h`; integration role is block/storage transport over virtqueues. Risks: packed structs and configurable `VIRTIO_SCSI_CDB_SIZE`/`SENSE_SIZE` make compile-time size expectations important.
