# Research: sources/bpf-next/include/linux/mfd/rdc321x.h

Source group: `group-003779-47a9ac0cff72`
Grouped report: `Docs/researches/groups/group-003779-47a9ac0cff72_research.md`

## `sources/bpf-next/include/linux/mfd/rdc321x.h`
- Purpose: small header for RDC321x southbridge MFD children, mainly GPIO and watchdog.
- Important symbols/configuration: PCI config-space offsets (`RDC321X_WDT_CTRL`, `RDC321X_GPIO_*`) and two pdata structs carrying the southbridge `pci_dev *`; GPIO pdata also carries `max_gpios`, with a global `RDC321X_NUM_GPIO` of 59.
- Dependencies/integration: depends on PCI and basic types; the MFD parent hands the southbridge PCI device down to child watchdog/GPIO drivers through these pdata structs.
- Risks/study notes: this interface is tightly coupled to PCI config-register access and assumes fixed southbridge register layout. Confirm which child uses `RDC321X_NUM_GPIO` versus the runtime `max_gpios` field before assuming all 59 lines are valid.
