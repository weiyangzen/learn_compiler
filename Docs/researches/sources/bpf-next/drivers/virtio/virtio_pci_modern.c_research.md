# Research: sources/bpf-next/drivers/virtio/virtio_pci_modern.c

Source group: `group-003509-8f1647ccdd94`
Grouped report: `Docs/researches/groups/group-003509-8f1647ccdd94_research.md`

## `sources/bpf-next/drivers/virtio/virtio_pci_modern.c`
- Purpose: modern virtio-pci transport backend, including extended feature negotiation, queue reset support, admin virtqueue bring-up, shared-memory region discovery, and VF admin command helpers.
- Important symbols/config:
  - Feature/config ops: `vp_get_features`, `vp_finalize_features`, `vp_get/set`, `vp_generation`, status/reset, VQ reset enable/disable hooks.
  - Admin queue path: `vp_modern_avq_done`, `vp_modern_admin_cmd_exec`, `virtio_pci_admin_cmd_list_init`, `virtio_pci_admin_cmd_cap_init`, dev-parts enablement.
  - Exported VF admin APIs: `virtio_pci_admin_has_dev_parts`, `virtio_pci_admin_mode_set`, object create/destroy, metadata get, dev-parts get/set.
- Dependencies: low-level modern helpers from `virtio_pci_modern_dev.c`, common PCI transport, virtio admin command ABI, IDA allocator, PCI shared-memory capabilities.
- Integration role:
  - `virtio_pci_modern_probe()` selects config ops with or without device-specific config space, installs backend callbacks, and initializes admin-VQ lock.
  - `vp_modern_find_vqs()` uses generic queue discovery then explicitly enables queues in common config.
  - On `DRIVER_OK`, admin queue activation queries supported commands/caps and programs optional driver capabilities.
- Risks:
  - Admin queue execution returns `-status` from device status codes; callers need to treat these as transport-specific negatives.
  - Queue reset flow manipulates IRQ lists and `vq->reset`; incorrect sequencing can drop callbacks.
  - Capability-size checks in `vp_check_common_size()` are critical for optional fields like `queue_reset` and admin queue fields.
  - Shared-memory capability parsing rejects overflow/out-of-range BAR windows but only for visible capability types.
- Study notes: split study into three layers: generic config/queue ops, admin-VQ execution path, then VF-facing exported admin helpers.
