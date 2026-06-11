# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_local.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_local.h`
Convenience macros for SP DMEM symbol addressing and typed loads/stores against `SP0_ID`. It is a caller-facing ergonomic layer; the main study note is that it is explicitly SP0-centric and macro-based, so it sacrifices type safety and multi-SP generality.
