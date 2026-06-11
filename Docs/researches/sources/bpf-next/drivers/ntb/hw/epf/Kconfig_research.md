# Research: sources/bpf-next/drivers/ntb/hw/epf/Kconfig

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/epf/Kconfig`
Kconfig entry for the generic PCI endpoint-function NTB host-side driver.

Important symbols/configuration:
- `NTB_EPF`: tristate.
- Help text positions it as support for configurable endpoint-based NTB implementations.

Dependencies/integration:
- Enables the EPF host driver in `ntb_hw_epf.c`.

Risks:
- None in this file.

Study notes:
- This backend is conceptually different from vendor-fixed NTBs: it talks to a configurable endpoint-side NTB function.
