# Research: sources/bpf-next/drivers/edac/mpc85xx_edac.h

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/mpc85xx_edac.h`
- Purpose: hardware definition header for the MPC85xx EDAC driver.
- Important symbols: module strings (`MPC85XX_REVISION`, `EDAC_MOD_STR`), L2 register offsets and bit masks, PCI/PCIe error register offsets and masks, and the per-device private-data structs `mpc85xx_l2_pdata` and `mpc85xx_pci_pdata`.
- Dependencies: consumed by `mpc85xx_edac.c`; assumes EDAC printk helpers and kernel integer types.
- Integration role: centralizes register map/bitfield knowledge so probe/check code can stay readable.
- Risks: raw numeric offsets/masks are architecture-specific and easy to misuse if reused across SoC variants without validation.
- Study notes: this header carries the ABI between the C driver and the controller register layout.
