# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_regs.h

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_regs.h`
- Purpose: register map, descriptor layouts, event formats, vendor-capability table formats, and design-parameter constants for EF100/Riverhead hardware.
- Important symbols/configuration: BAR-discovery structures (`ESF_GZ_VSEC_*`, `ESF_GZ_CFGBAR_*`), MMIO register offsets (`ER_GZ_*`), RX/TX descriptor field definitions, event type enums (`ESE_GZ_EF100_EV_*`), RX prefix layout, design-parameter TLV enums/defaults (`ESE_EF100_DP_GZ_*`), and host-interface constants like `ESE_GZ_FCW_LEN` and `ESE_GZ_RX_PKT_PREFIX_LEN`.
- Dependencies: consumed throughout `ef100.c`, `ef100_nic.c`, and likely RX/TX-specific files not shown.
- Integration role: this file is the ABI surface between driver and EF100 hardware/firmware tables; parsing and MMIO logic elsewhere is almost entirely driven by these constants.
- Risks: many fields encode widths/shifts that must match hardware exactly; subtle misuse of byte-vs-bit shift constants would break capability parsing, queue doorbells, or descriptor construction.
- Study notes: prioritize these groups when reading with code: VSEC/CFGBAR definitions for PCI discovery, event/ring registers for queue processing, RX/TX descriptor formats for datapath, then design-parameter enums for probe-time compatibility checks.
