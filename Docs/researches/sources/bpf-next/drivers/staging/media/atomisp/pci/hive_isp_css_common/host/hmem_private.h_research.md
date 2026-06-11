# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/hmem_private.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/hmem_private.h`
Single helper returning `HMEM_SIZE * sizeof(hmem_data_t)` after validating the HMEM ID. It is a size-query convenience layer; study note is that size is fully static and not device-specific beyond the asserted ID range.
