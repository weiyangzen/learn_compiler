# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/fpga_defs.h

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/fpga_defs.h`
- Purpose: FPGA-specific register map and bitfield definitions for alternate/non-ASIC hardware blocks such as MI0 and GMAC.
- Important symbols/configuration: FPGA interrupt causes/enables (`FPGA_PCIX_INTERRUPT_*`, `FPGA_TP_INTERRUPT_*`, `FPGA_GMAC_INTERRUPT_*`), MI0 MDIO registers/fields, and GMAC CSR/register-layout macros like `MAC_REG_CSR(idx)`.
- Dependencies/integration: serves as low-level hardware description for code paths targeting FPGA implementations rather than the ASIC register map in `regs.h`.
- Risks/study notes: it is pure register ABI with no validation or typing; many names overlap conceptually with ASIC-side definitions, so mixing `fpga_defs.h` and `regs.h` semantics would be an easy source of subtle bugs.
