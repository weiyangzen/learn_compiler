# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pci.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pci.h`
- Purpose: Shared PCI device object and PM-entity registration API.
- Important symbols: `struct t7xx_addr_base`, `struct t7xx_pci_dev`, `enum t7xx_mode`, `struct md_pm_entity`, `enum t7xx_pm_id`.
- Dependencies/integration: Central type included by most t7xx files; gives access to BAR-derived base addresses, interrupt vectors, modem pointer, CCMNI controller, PM completions, and mode/debug state.
- Risks/study notes: `t7xx_pci_dev` aggregates many lifetimes. `sleep_disable_count` is a plain counter protected by `md_pm_lock`; matching disable/enable calls must stay balanced across all call sites.
