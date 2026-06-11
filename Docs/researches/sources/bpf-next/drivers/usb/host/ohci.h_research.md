# Research: sources/bpf-next/drivers/usb/host/ohci.h

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci.h`
- Shared ABI/internal contract for the whole OHCI subsystem: hardware descriptor layouts, register definitions, quirk flags, controller state, endian conversion helpers, and exported core function declarations.
- Important symbols/config: `struct ed`, `struct td`, `struct ohci_hcca`, `struct ohci_regs`, `struct ohci_hcd`, `urb_priv_t`, condition-code mappings `cc_to_error[]`, quirk flags (`OHCI_QUIRK_*`), endian helpers (`ohci_readl/writel`, `cpu_to_hc*`, `hc*_to_cpu`), frame-number helpers, root-hub accessors, and `struct ohci_driver_overrides`.
- Dependencies/integration: every source file here depends on this header for data layout and MMIO/descriptor endianness behavior; compile-time `CONFIG_USB_OHCI_*` options directly shape runtime semantics. Risks/study notes: this file defines the low-level invariants; descriptor alignment, `TD_MASK`/`ED_MASK`, endian-switching, `OHCI_QUIRK_FRAME_NO`, and state/list fields in `struct ohci_hcd` are the key foundations to understand before reading queue or bus-glue logic.
