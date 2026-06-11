# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_core.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_core.c`
- Purpose: main VFIO PCI core device implementation covering enable/disable lifecycle, VFIO ioctls, runtime PM, mmap, hot reset orchestration, SR-IOV token enforcement, and device registration.
- Important symbols: module parameters as globals `nointxmask`, `disable_vga`, `disable_idle_d3`; lifecycle entry points `vfio_pci_core_enable()`, `vfio_pci_core_disable()`, `vfio_pci_core_register_device()`, `vfio_pci_core_unregister_device()`; ioctl/read/write/mmap entry points exported for derived drivers.
- IOCTL surface: `vfio_pci_core_ioctl()` handles device info, region/IRQ info, IRQ setup, reset, hot reset, ioeventfd; `vfio_pci_core_ioctl_feature()` adds low-power entry/exit, VF token update, and dma-buf feature plumbing.
- Power/reset integration: `vfio_pci_set_power_state()` wraps PCI PM with save/restore for NoSoftRst devices; runtime PM feature paths toggle `pm_runtime_engaged` and wake eventfds; reset paths consistently force D0, zap BAR mappings, coordinate dma-buf revocation, and may escalate from FLR to slot/bus reset via `vfio_pci_dev_set_*`.
- Device grouping/security: dev_set assignment chooses PF/root/slot/bus granularity for reset domains; hot reset eligibility requires all affected PCI devices be inside the same VFIO-owned set/group/iommufd context; SR-IOV VF access is gated by shared UUID token matching in `vfio_pci_core_match_token_uuid()`.
- Risks/study notes: locking is non-trivial (`dev_set->lock`, `memory_lock`, `igate`, runtime PM refs, PCI device locks); several paths assume reset/power side effects can happen outside VFIO, so saved-state restoration and `needs_reset` bookkeeping are easy places for regressions.
