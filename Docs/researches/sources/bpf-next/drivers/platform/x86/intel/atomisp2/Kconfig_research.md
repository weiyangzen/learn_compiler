# Research: sources/bpf-next/drivers/platform/x86/intel/atomisp2/Kconfig

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/atomisp2/Kconfig`
- Purpose: config for AtomISP2 support helpers on Bay Trail/Cherry Trail.
- Important configuration: hidden `INTEL_ATOMISP2_PDX86` umbrella symbol, selectable by `INTEL_ATOMISP2_LED` and `INTEL_ATOMISP2_PM`; PM driver excludes `INTEL_ATOMISP`.
- Integration role: enables LED repurposing driver and dummy/power-management PCI driver.
- Risks/study notes: both drivers are platform-specific workaround drivers rather than full ISP enablement.
