# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gdc.c

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gdc.c`
Implements host LUT programming (`gdc_lut_store`), coefficient-layout conversion for ISP-side consumption, and a unity-scale helper. The critical study point is LUT packing: two 14-bit coefficients are packed into each 32-bit word after masking, so callers must already provide correctly encoded signed coefficients.
