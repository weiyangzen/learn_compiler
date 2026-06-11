# Research: sources/bpf-next/arch/sh/include/asm/pci.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/pci.h`
- Purpose/key symbols: SH PCI controller abstraction. `pci_channel` models a host bridge, exposes early config-space accessors, timer/error hooks, registration, platform IRQ mapping, and PCI-domain helpers.
- Dependencies/integration/risks: Integrates with generic PCI scan/probe, raw config lock, SH DMA/static mapping assumptions, and per-board IRQ routing. Risk is heavy board-controller coupling and early config access correctness before full PCI init.
