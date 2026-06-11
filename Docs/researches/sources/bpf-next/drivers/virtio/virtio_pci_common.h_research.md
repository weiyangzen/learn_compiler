# Research: sources/bpf-next/drivers/virtio/virtio_pci_common.h

Source group: `group-003509-8f1647ccdd94`
Grouped report: `Docs/researches/groups/group-003509-8f1647ccdd94_research.md`

## `sources/bpf-next/drivers/virtio/virtio_pci_common.h`
- Purpose: shared declarations for virtio-pci transports, queue metadata, admin-queue state, exported helpers, and admin-command capability bitmaps.
- Important symbols/config:
  - `struct virtio_pci_vq_info`: wraps a `virtqueue`, list node, and MSI-X vector.
  - `struct virtio_pci_admin_vq`: admin virtqueue metadata, lock, supported command/cap bitmaps, object ID allocator, and queue name/index.
  - `struct virtio_pci_device`: master per-device object containing embedded `virtio_device`, legacy/modern unions, IRQ/list state, queue array, admin queue, and backend function pointers.
  - Bitmaps: `VIRTIO_LEGACY_ADMIN_CMD_BITMAP`, `VIRTIO_DEV_PARTS_ADMIN_CMD_BITMAP`, and config-gated `VIRTIO_ADMIN_CMD_BITMAP`.
- Dependencies: virtio core, PCI, virtio ring, modern/legacy headers, admin command definitions, `ida` indirectly via admin queue users.
- Integration role: this header is the contract between `virtio_pci_common.c`, legacy backend, modern backend, and admin helper modules.
- Risks:
  - Function pointer contract is central; probe must populate the right callbacks before generic paths run.
  - Admin command bitmap changes alter exported VF capabilities.
  - The comment explicitly warns legacy IO assumptions are architecture-sensitive; config gating matters.
- Study notes: understand `struct virtio_pci_device` first; most cross-file control flow hangs off its callback slots and queue/admin substructures.
