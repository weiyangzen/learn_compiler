# Research: sources/bpf-next/drivers/resctrl/Kconfig

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/resctrl/Kconfig`
- Purpose: Kconfig surface for the Arm64 MPAM driver and its optional resctrl/KUnit pieces.
- Important symbols/config: `ARM64_MPAM_DRIVER` gates the driver, depends on `ARM64 && ARM64_MPAM`, and selects `ACPI_MPAM` on ACPI systems. `ARM64_MPAM_DRIVER_DEBUG` adds debug logging. `MPAM_KUNIT_TEST` enables unit tests when KUnit is on. `ARM64_MPAM_RESCTRL_FS` is an internal bool defaulted on when both MPAM and `RESCTRL_FS` are enabled.
- Integration role: ties the MPAM device driver into ACPI firmware discovery and optionally into resctrl.
- Risks/study notes: `ARM64_MPAM_RESCTRL_FS` is hidden but force-selects `RESCTRL_RMID_DEPENDS_ON_CLOSID` and `RESCTRL_ASSIGN_FIXED`, so enabling MPAM subtly reshapes resctrl behavior.
