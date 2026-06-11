# Research: sources/bpf-next/drivers/iommu/virtio-iommu.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/iommu/virtio-iommu.c`
- Purpose: Virtio IOMMU transport driver that exposes a Linux IOMMU implementation backed by virtqueue request/event protocols and an in-kernel interval tree of mappings.
- Important symbols: `struct viommu_dev`, `viommu_domain`, `viommu_endpoint`, `viommu_mapping`; request path `__viommu_add_req()`, `viommu_send_req_sync()`, `viommu_sync_req()`; mapping tree helpers `viommu_add_mapping()`, `viommu_del_mappings()`, `viommu_replay_mappings()`.
- Dependencies/integration: depends on virtio feature bits/config from `uapi/linux/virtio_iommu.h`, generic IOMMU core, `interval_tree`, MSI reserved-region helpers, DT `of_xlate`, and virtqueue event handling for faults.
- Behavior notes: mappings are tracked locally even when detached so they can be replayed on later reattach; identity domains either use device bypass (`VIRTIO_IOMMU_F_BYPASS_CONFIG`) or synthesize identity mappings while skipping reserved regions; requests can be queued asynchronously and flushed through `iotlb_sync`.
- Risks/study notes: local mapping tree is authoritative for `iova_to_phys()` and detach/reattach replay, so divergence from device state is the main correctness concern; `UNMAP` intentionally cannot split an existing MAP-created interval; request completion is polled from the virtqueue under a spinlock, so stack-backed writeback buffers would be unsafe outside the documented locking discipline.
