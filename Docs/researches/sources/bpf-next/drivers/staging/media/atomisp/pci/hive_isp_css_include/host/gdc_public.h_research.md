# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/gdc_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/gdc_public.h`
GDC host API centered on LUT programming: `gdc_lut_store`, LUT format conversion for ISP consumption, and `gdc_get_unity`. It relies on `gdc_ID_t` and `HRT_GDC_N` from external headers, and comments document hardware-specific layout/format assumptions. Key risk is ABI/device specificity: callers must not partially update LUTs and must honor hidden hardware encoding rules.
