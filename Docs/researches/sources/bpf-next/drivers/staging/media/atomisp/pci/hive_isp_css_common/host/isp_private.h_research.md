# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/isp_private.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/isp_private.h`
Comprehensive host ISP access layer: control register load/store/bit ops, DMEM block/scalar access, and `isp_2w_cat_1w()` packing. It optionally switches backend based on `HRT_MEMORY_ACCESS`; study it as the core host-to-ISP transport API, with the main risk being low-level raw access correctness rather than policy.
