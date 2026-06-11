# Research: sources/bpf-next/include/uapi/linux/virtio_pmem.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_pmem.h`
Purpose: minimal UAPI for virtio-pmem config and flush command/response. Key items are feature bit `VIRTIO_PMEM_F_SHMEM_REGION`, `VIRTIO_PMEM_SHMEM_REGION_ID`, `struct virtio_pmem_config`, request type `FLUSH`, and tiny req/resp structs. Depends on `types.h`, `virtio_ids.h`, `virtio_config.h`; integration role is exposing pmem range plus flush semantics. Risk/study note: semantics are intentionally sparse; actual persistence correctness depends on command ordering outside this header.
