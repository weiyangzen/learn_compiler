# Research: sources/bpf-next/drivers/virtio/virtio_pci_admin_legacy_io.c

Source group: `group-003509-8f1647ccdd94`
Grouped report: `Docs/researches/groups/group-003509-8f1647ccdd94_research.md`

## `sources/bpf-next/drivers/virtio/virtio_pci_admin_legacy_io.c`
- Purpose: SR-IOV admin-queue helpers that let a PF proxy legacy configuration-space style operations for a VF/member device.
- Important symbols/config:
  - `virtio_pci_admin_has_legacy_io()` checks PF availability, `VIRTIO_F_ADMIN_VQ`, and that `supported_cmds` contains `VIRTIO_LEGACY_ADMIN_CMD_BITMAP`.
  - Internal helpers: `virtio_pci_admin_legacy_io_write()` and `_read()` build `virtio_admin_cmd` requests with SR-IOV `group_type` and `group_member_id = vf_id + 1`.
  - Exported APIs cover common cfg read/write, device cfg read/write, and notify BAR/offset lookup.
- Dependencies: PF lookup via `virtio_pci_vf_get_pf_dev()`, modern admin queue execution via `vp_modern_admin_cmd_exec()`, virtio admin command structs from `linux/virtio_pci_admin.h`, PCI SR-IOV VF numbering.
- Integration role: this file is a thin RPC layer for VF-facing consumers that need legacy IO semantics without direct legacy BAR access.
- Risks:
  - Callers must serialize access per VF/device; file does not enforce ordering.
  - Offsets/sizes are `u8`, so request format is intentionally narrow.
  - Support is all-or-nothing for the legacy command bitmap.
  - `notify_info` scans returned entries linearly and fails with `-ENOENT` if flags do not match exactly.
- Study notes: pair this with `virtio_pci_modern.c` admin-queue execution and `virtio_pci_common.h` bitmaps to understand how PF capabilities gate VF helpers.
