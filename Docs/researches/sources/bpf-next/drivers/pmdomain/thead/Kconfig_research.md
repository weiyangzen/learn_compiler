# Research: sources/bpf-next/drivers/pmdomain/thead/Kconfig

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/thead/Kconfig`
Purpose: user-visible tristate for TH1520 PM domains. Dependencies: requires `TH1520_AON_PROTOCOL` and selects `REGMAP_MMIO` plus `AUXILIARY_BUS`. Integration role: enables the AON-firmware-backed domain controller and its auxiliary children.
