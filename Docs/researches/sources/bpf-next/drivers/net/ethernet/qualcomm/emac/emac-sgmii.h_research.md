# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii.h`
Purpose: public interface and state container for the EMAC internal SGMII PHY block. Important symbols are `struct sgmii_ops` and `struct emac_sgmii`, which hold MMIO bases, IRQ, decode-error counter, and lifecycle callbacks. Dependencies are intentionally light: forward declarations plus Linux atomic/MMIO types via includers. Study notes: this header is the contract between the generic EMAC core and the SoC-specific SGMII init files.
