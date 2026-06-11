# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gdc_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gdc_global.h`
Shared GDC parameter-memory contract: packed parameter indices, fragment count, coordinate scaling constants, channel/bpp enums, and the scale/warp parameter structs. It bridges generic GDC code and system-specific register programming; study it together with `gdc_v2_defs.h`, especially the packed `params[]` ABI and internal-vs-external precision split.
