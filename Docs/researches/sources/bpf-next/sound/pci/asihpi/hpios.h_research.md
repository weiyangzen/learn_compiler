# Research: sources/bpf-next/sound/pci/asihpi/hpios.h

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpios.h`
- Purpose: Linux-specific HPI platform header defining OS macros, DMA handle types, ioctl ABI, locking wrappers, and per-adapter driver state.
- Important symbols: `struct consistent_dma_area`, `struct hpi_ioctl_linux`, `HPI_IOCTL_LINUX`, `struct hpios_spinlock`, `cond_lock()` / `cond_unlock()`, and `struct hpi_adapter`.
- Dependencies/integration: centralizes kernel includes and shapes how HPI code deals with lock context, ioctl ABI, DMA memory, and PCI driver private data.
- Risks: `hpios_spinlock.lock_context` is mutable shared state on the lock object itself, so correctness relies on strict lock/unlock pairing; `hpios_locked_mem_get_phys_addr()` narrows `dma_addr_t` into `u32`.
- Study notes: this file explains many conventions that otherwise look odd in `hpimsgx.c` and `hpioctl.c`, especially mixed atomic/non-atomic locking.
