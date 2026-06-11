# Research: sources/bpf-next/drivers/usb/host/ehci.h

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci.h`
- Purpose/key symbols: Core EHCI private ABI/header defining endian-aware HC types (`__hc32`, `cpu_to_hc32`, `hc32_to_cpu`), `struct ehci_hcd`, QTD/QH/ITD/SITD/FSTN layouts, periodic scheduling metadata, TT bookkeeping, quirk flags, timer-event enum ordering, and helper macros such as `QH_NEXT`, `EHCI_LIST_END`, `IS_SHORT_READ`, and `ehci_readl/writel`. It also declares the external core entry points (`ehci_setup`, `ehci_suspend`, `ehci_resume`, `ehci_init_driver`, etc.).
- Dependencies/integration/risks: This header is the contract shared across all glue drivers and the core queue/scheduler/timer code, and it contains multiple config-conditional ABI differences for big-endian descriptors/MMIO and platform quirks. Study this first for field ownership and state machines; risks come from bitfield-heavy hardware overlays and the requirement that timer enum order stay synchronized with tables in `ehci-timer.c`.
