# Research: sources/bpf-next/drivers/soc/fsl/rcpm.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fsl/rcpm.c`
- Purpose: QorIQ RCPM PM helper that aggregates wakeup-source bitmasks into IPPDEXPCR registers during suspend preparation.
- Important symbols/config: `struct rcpm`, `rcpm_pm_prepare()`, `#fsl,rcpm-wakeup-cells`, optional `little-endian` property, and LS1021A erratum helper `copy_ippdexpcr1_setting()`.
- Dependencies/integration: walks global wakeup sources, reads per-device firmware property `fsl,rcpm-wakeup`, and writes the mapped RCPM register window during `.prepare`.
- Risks/study notes: behavior depends on wakeup sources being attached to parent devices carrying the property. ACPI mode assumes a single RCPM controller. The LS1021A workaround writes SCFG spare state because `IPPDEXPCR1` cannot be read back.
