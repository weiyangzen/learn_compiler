# Research: sources/bpf-next/include/uapi/linux/vfio.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/vfio.h`
- Purpose: primary userspace ABI for VFIO containers, groups, devices, and IOMMU operations via `/dev/vfio/*`; this header defines ioctl numbers, fixed structs, capability-chain conventions, and feature negotiation.
- Important symbols: `VFIO_GET_API_VERSION`, `VFIO_CHECK_EXTENSION`, `VFIO_SET_IOMMU`; device/group info structs (`vfio_group_status`, `vfio_device_info`, `vfio_region_info`, `vfio_irq_info`, `vfio_irq_set`); feature multiplexor `VFIO_DEVICE_FEATURE`; migration FSM (`enum vfio_device_mig_state`); legacy PCI/CCW/AP fixed region/IRQ indexes; Type1 and SPAPR IOMMU structs and ioctls.
- Dependencies/integration: depends on `linux/types.h`, `linux/ioctl.h`, `linux/stddef.h`; `vfio_zdev.h` explicitly extends its capability IDs; designed for kernel/userspace ABI growth through `argsz`, `flags`, `cap_offset`, and linked `vfio_info_cap_header` chains instead of embedding struct sizes in ioctl encodings.
- Risks/study notes: ABI consumers must zero reserved fields, set `argsz` correctly, and respect capability/feature flags before reading trailing fields or flexible arrays; many paths have legacy-vs-cdev semantics, migration has complex state/error rules, and several capabilities are marked deprecated but remain ABI-visible.
