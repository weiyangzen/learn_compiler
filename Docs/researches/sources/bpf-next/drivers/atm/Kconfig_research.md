# Research: sources/bpf-next/drivers/atm/Kconfig

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/atm/Kconfig`
Purpose: Kconfig entry point for ATM device drivers in this subset. Important symbols/config: `ATM_DRIVERS` gates the submenu on `NETDEVICES && ATM`, and `ATM_SOLOS` is the only concrete driver option shown, a PCI tristate that selects `FW_LOADER`. Dependencies/integration: enables or suppresses building the Solos PCI ATM driver tree. Risks: none in logic beyond the usual dependency gating; the submenu itself intentionally adds no code. Study notes: help text makes the menu/submenu split explicit and clarifies that `ATM_SOLOS` depends on PCI plus firmware loading.
