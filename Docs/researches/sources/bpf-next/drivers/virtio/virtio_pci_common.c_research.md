# Research: sources/bpf-next/drivers/virtio/virtio_pci_common.c

Source group: `group-003509-8f1647ccdd94`
Grouped report: `Docs/researches/groups/group-003509-8f1647ccdd94_research.md`

## `sources/bpf-next/drivers/virtio/virtio_pci_common.c`
- Purpose: shared virtio-pci transport layer used by both legacy and modern PCI implementations: probing, interrupt strategy, virtqueue discovery, PM hooks, SR-IOV control, and reset/error handling.
- Important symbols/config:
  - Module param `force_legacy` optionally biases transitional devices to legacy mode.
  - Core helpers: `vp_find_vqs()`, `vp_del_vqs()`, `vp_notify()`, `vp_synchronize_vectors()`, `vp_set_vq_affinity()`.
  - IRQ/vector policy enum `vp_vq_vector_policy` drives fallback from per-VQ MSI-X to shared MSI-X to INTx.
  - PCI driver hooks: `virtio_pci_probe/remove`, `sriov_configure`, reset prepare/done.
- Dependencies: `virtio_pci_common.h` structs/callbacks, `virtio_pci_legacy_*`, `virtio_pci_modern_*`, PCI/MSI-X APIs, virtio core registration, SR-IOV APIs.
- Integration role:
  - `virtio_pci_probe()` allocates `virtio_pci_device`, enables PCI, chooses modern or legacy probe path, then registers the virtio device.
  - `vp_find_vqs_*()` allocates queue metadata, requests interrupts, and delegates queue-specific setup to the active backend.
  - Maintains two IRQ dispatch lists: normal `virtqueues` and `slow_virtqueues` sharing the config vector.
  - Exposes PF lookup for VF admin helpers through `virtio_pci_vf_get_pf_dev()`.
- Risks:
  - Cleanup paths are dense: per-VQ IRQs, shared IRQs, affinity masks, vectors, and queue metadata must stay consistent.
  - Queue index handling differs when an admin queue exists; backend `avq_index()` correctness matters.
  - Surprise removal relies on `virtio_break_device()` before teardown.
  - SR-IOV enablement is restricted to `DRIVER_OK` and unassigned VFs; misuse returns hard failures.
- Study notes: start with `virtio_pci_probe()`, then `vp_find_vqs()`, then compare how legacy/modern backends populate `setup_vq`, `del_vq`, and `config_vector`.
