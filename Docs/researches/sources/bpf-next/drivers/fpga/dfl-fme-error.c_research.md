# Research: sources/bpf-next/drivers/fpga/dfl-fme-error.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-error.c`
- Purpose: FME global error-management feature exposing PCIe/FME/RAS error state, injection control, masking, and IRQ ioctls.
- Important symbols: sysfs RW entries for `pcie0_errors`, `pcie1_errors`, `fme_errors`, `inject_errors`; RO entries for nonfatal/catfatal/first/next errors; `fme_err_mask()` globally masks or unmasks error sources.
- Dependencies/integration: feature group `fme_global_err_group` is visible only if `FME_FEATURE_ID_GLOBAL_ERR` is enumerated; feature ops init/uninit manage masks and ioctl delegates IRQ setup.
- Risks/study notes: clear operations require the written value to match the current error register; revision 0 hardware permanently masks `MBP_ERROR` as a documented workaround.
