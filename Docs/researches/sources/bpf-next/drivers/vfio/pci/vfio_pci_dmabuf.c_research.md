# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_dmabuf.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_dmabuf.c`
- Purpose: exports VFIO PCI BAR-backed peer-to-peer dma-bufs and manages revocation when BAR memory becomes inaccessible.
- Important symbols: private object `struct vfio_pci_dma_buf`; dma-buf ops `vfio_pci_dmabuf_ops`; feature entry `vfio_pci_core_feature_dma_buf()`; helper exports `vfio_pci_dma_buf_iommufd_map()`, `vfio_pci_core_fill_phys_vec()`, `vfio_pci_core_get_dmabuf_phys()`.
- Core flow: userspace requests `VFIO_DEVICE_FEATURE_DMA_BUF`, passes BAR-relative page-aligned ranges, driver resolves physical vectors through `pci_ops->get_dmabuf_phys`, exports a dma-buf, and tracks it on `vdev->dmabufs` under `memory_lock`.
- Dependencies/integration: relies on P2PDMA provider discovery, dma-resv locking, `vfio_device_try_get_registration()` lifetime pinning, and `__vfio_pci_memory_enabled()` to decide initial `revoked` state; core power/config code calls `vfio_pci_dma_buf_move()` and `vfio_pci_dma_buf_cleanup()`.
- Revocation model: `revoked` blocks new attach/map; `vfio_pci_dma_buf_move()` invalidates mappings and waits for outstanding map refs via `kref`/`completion`; `cleanup()` detaches dma-bufs from the device before device teardown.
- Risks/study notes: multi-range iommufd fast path is explicitly unsupported; revoke/unrevoke sequencing is delicate because it mixes file liveness, dma-resv invalidation, and completion waits under `memory_lock`.
