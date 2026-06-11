# Research: sources/bpf-next/drivers/ntb/Kconfig

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/Kconfig`
Top-level Kconfig menu for the NTB subsystem. It defines the core framework and transport option, and includes hardware/test submenus.

Important symbols/configuration:
- `NTB`: tristate root option, depends on `PCI`.
- `NTB_MSI`: optional MSI interrupt forwarding support, depends on `PCI_MSI`.
- `NTB_TRANSPORT`: optional client transport layer.
- Includes `drivers/ntb/hw/Kconfig` and `drivers/ntb/test/Kconfig`.

Dependencies/integration:
- Governs build visibility for framework, hardware backends, tests, and transport client.

Risks:
- `NTB_MSI` explicitly requires hardware-driver support and an extra memory window; enabling it without matching backend support would not help clients.

Study notes:
- This file defines the layering: core framework first, then hardware backends, then clients/tests.
