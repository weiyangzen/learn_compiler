# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_pci.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_pci.h`
- Purpose: packed 64-bit PCI/subsystem ID constants and masks for aic7xxx product detection.
- Important symbols/config: `ID_ALL_MASK`, `ID_DEV_VENDOR_MASK`, `ID_9005_GENERIC_MASK`, `ID_*` constants for AHA/AIC boards, SISL exclusion mask/ID.
- Dependencies/integration: consumed by `aic7xxx_osm_pci.c` ID tables and `aic7xxx_pci.c` identity matching; relies on `aiclib.h` ID-expansion macros.
- Risks/study notes: constants encode device/vendor/subdevice/subvendor in one 64-bit value, so understanding matching requires reading `ahc_compose_id()` and the masks together; easy place for silent mis-detection if IDs or masks are edited incorrectly.
