# Research: sources/bpf-next/include/uapi/linux/virtio_iommu.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_iommu.h`
Purpose: full virtio-iommu wire format, including config, attach/detach/map/unmap/probe requests, status codes, and fault reporting. Important symbols: feature bits `VIRTIO_IOMMU_F_*`, request type/status enums, mapping flags, `struct virtio_iommu_req_*`, flexible-array `virtio_iommu_req_probe`, and `struct virtio_iommu_fault`. Depends on `linux/types.h`; integration role is device/driver/backend ABI for DMA-domain management. Risks: many packed semantic assumptions without explicit `packed`; probe properties are variable-length and 8-byte aligned by contract, so parser correctness matters.
