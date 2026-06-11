# Research: sources/bpf-next/drivers/virt/vboxguest/vmmdev.h

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virt/vboxguest/vmmdev.h`
- Purpose: local definition of the VirtualBox VMMDev protocol ABI used by this driver.
- Important symbols: `struct vmmdev_memory`, `struct vmmdev_request_header`, event bits (`VMMDEV_EVENT_*`), capability bits (`VMMDEV_GUEST_SUPPORTS_*`), mouse flags, request structs (`vmmdev_mask`, `vmmdev_guest_info*`, `vmmdev_memballoon_*`, `vmmdev_heartbeat`, `vmmdev_hgcm_*`), and protocol constants like `VMMDEV_MAX_VMMDEVREQ_SIZE`.
- Dependencies: imports `linux/vbox_vmmdev_types.h` and common kernel types; many structs use `VMMDEV_ASSERT_SIZE` to preserve wire layout.
- Integration role: defines the binary contract between guest driver and VirtualBox host, including MMIO layout, port request format, and all request payloads used in the visible code.
- Risks: ABI sensitivity is high; even small field/layout changes would break host communication. Some legacy quirks are documented, such as LE balloon config and duplicated version data in `guest_info2.name`.
- Study notes: this header is the main map for understanding core/request code; event/capability masks are intentionally small fixed bitfields, while HGCM supports both direct scalar params and page-list-backed buffers.
