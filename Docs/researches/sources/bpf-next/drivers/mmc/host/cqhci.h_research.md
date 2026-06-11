# Research: sources/bpf-next/drivers/mmc/host/cqhci.h

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/cqhci.h`
- Purpose: register map, bitfield definitions, crypto layout definitions, host data structures, and inline MMIO accessors for the CQHCI subsystem.
- Important symbols/config: register offsets like `CQHCI_CFG`, `CQHCI_CTL`, `CQHCI_TDLBA`, interrupt bits `CQHCI_IS_*`, descriptor field macros `CQHCI_VALID/END/ACT/...`, crypto capability/config unions, `struct cqhci_host`, and `struct cqhci_host_ops`.
- Dependencies: Linux bitfield helpers, spinlocks/completions/waitqueues, arch I/O helpers, MMC types, and optional `CONFIG_MMC_CRYPTO`.
- Integration role: shared ABI contract between generic CQHCI code and platform-specific users. `struct cqhci_host_ops` is the extension surface for controller quirks and vendor register semantics.
- Risks: descriptor macros directly encode hardware format; any misuse in callers corrupts submission ABI. `struct cqhci_host` mixes runtime state, DMA pointers, and crypto metadata, so partial initialization bugs are plausible.
- Study notes: read this before `cqhci-core.c`; it defines nearly all hardware-facing semantics and the callback model.
