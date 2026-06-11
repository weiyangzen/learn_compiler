# Research: sources/bpf-next/drivers/staging/media/atomisp/Kconfig

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/Kconfig`
- Purpose: config entrypoint for Intel Atom ISP staging support and its sensor subdrivers.
- Key symbols/config: `INTEL_ATOMISP` boolean gate with platform dependencies; `VIDEO_ATOMISP` tristate for the main ISP driver; nested inclusion of `i2c/Kconfig` only when `VIDEO_ATOMISP` is enabled.
- Dependencies/integration: depends on x86/EFI/PCI/ACPI plus several media/platform subsystems (`INTEL_SKL_INT3472`, `IPU_BRIDGE`, `PMIC_OPREGION`, etc.).
- Risks/study notes: sensor subdrivers are intentionally tied to AtomISP and not general-purpose V4L2 sensor drivers.
