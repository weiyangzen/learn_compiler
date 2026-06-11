# Research: sources/bpf-next/include/linux/amba/mmci.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/amba/mmci.h`
- Purpose: platform-data definition for MMCI/PL180 MMC host instances.
- Important symbols/configuration: `struct mmci_platform_data` exposes `ocr_mask` and optional `status()` callback for card presence detection when no GPIO line is supplied.
- Dependencies/integration: depends on MMC core voltage-mask definitions.
- Risks: `status()` is a board callback and may be inconsistent with GPIO/regulator-managed detection if both exist elsewhere.
- Study notes: this is a narrow legacy platform-data hook, not DT/ACPI-oriented configuration.
