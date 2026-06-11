# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_reg.h

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_reg.h`
- Purpose: raw register map and bit definitions for BR-series CT/CT2 ASICs.
- Important symbols/configuration: interrupt status/mask registers, semaphore/info registers, mailbox locations, PLL control bits, personality/port-map bits, halt/reset controls, CT2 NFC/WGN/CSI control, IOC state/use-count locations, and interrupt mask bitfields for CT and CT2.
- Dependencies/integration: this is the register vocabulary used by `bfa_ioc_ct.c` for IOC setup, failure sync, PLL init, and CT2 power-on, and by `bna_hw_defs.h` for interrupt-mask and doorbell macros.
- Risks/study notes: everything here is hardware-global and mostly numeric constants. Small mistakes in bit selection or using CT constants on CT2 paths would have wide impact and be difficult to debug.
