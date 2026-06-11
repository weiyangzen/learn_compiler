# Research: sources/bpf-next/drivers/edac/e7xxx_edac.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/e7xxx_edac.c`
- Purpose and integration: older PCI EDAC driver for Intel E7205/E7500/E7501/E7505 controllers; it focuses on DRAM CE/UE reporting and creates one EDAC MC plus a generic PCI control object.
- Important symbols and dependencies: `e7xxx_devs[]`, `e7xxx_pvt` with bridge/error device and remap info, `e7xxx_error_info`, and helpers for CE/UE extraction from controller error registers; `e7xxx_init_csrows()` derives row sizes and EDAC mode from `DRB/DRA/DRC`; `ctl_page_to_phys()` handles remap windows for software scrubbing/error reporting.
- Risks and study notes: comments note unresolved questions such as `FIXME - should use PAGE_SHIFT` and whether the channel finder is valid for both SECDED and S4ECD4ED; like `e752x`, it assumes a single controller instance and uses a global `e7xxx_pci`; there is no scrub configuration API here, only error polling/reporting.
