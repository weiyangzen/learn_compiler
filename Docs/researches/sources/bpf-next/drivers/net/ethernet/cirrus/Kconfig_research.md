# Research: sources/bpf-next/drivers/net/ethernet/cirrus/Kconfig

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cirrus/Kconfig`
- Purpose: Kconfig menu for Cirrus Ethernet drivers.
- Important configuration: `NET_VENDOR_CIRRUS` gates the menu; individual drivers are `CS89x0_ISA`, `CS89x0_PLATFORM`, `EP93XX_ETH`, and `MAC89x0`; hidden symbol `CS89x0` is selected by ISA/platform variants.
- Dependencies: architecture and bus conditions are explicit (`ISA`, `ARM`, `MAC`, `HAS_IOPORT_MAP`, `COMPILE_TEST`, `!PPC32`, etc.); `EP93XX_ETH` selects `MII`; `CS89x0_ISA` selects `NETDEV_LEGACY_INIT`.
- Integration role: controls which Cirrus Ethernet drivers are offered and how the common `cs89x0` object is enabled.
- Risks: the shared `CS89x0` symbol is not user-facing, so enablement depends on the select chain being correct; platform/ISA mutual exclusion is encoded only by dependency logic.
- Study notes: this is conventional kernel config plumbing; the noteworthy part is the split between hidden chipset support and frontend bus-specific options.
