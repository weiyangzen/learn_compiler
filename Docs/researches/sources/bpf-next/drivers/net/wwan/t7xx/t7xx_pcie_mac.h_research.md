# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pcie_mac.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pcie_mac.h`
- Purpose: Thin public interface for PCIe MAC helpers.
- Important symbols: `IREG_BASE(t7xx_dev)` accessor macro and declarations for ATR and interrupt helpers.
- Dependencies/integration: Included widely by PCI, MHCCIF, modem, and FSM code that need direct PCIe MAC register access.
- Risks/study notes: `IREG_BASE` expands straight into `pcie_mac_ireg_base`; callers assume BAR mapping and device probe initialization already succeeded.
