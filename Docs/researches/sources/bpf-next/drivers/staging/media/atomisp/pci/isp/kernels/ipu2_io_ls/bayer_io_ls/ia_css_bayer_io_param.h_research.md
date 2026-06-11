# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/bayer_io_ls/ia_css_bayer_io_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/bayer_io_ls/ia_css_bayer_io_param.h`
Purpose: Bayer IO param header that simply re-exports common IO param definitions. Important symbols: include of `../common/ia_css_common_io_param.h`. Dependencies: common IO header. Integration/risk: pure aliasing layer; include-guard naming omits trailing `_H`, matching local style but inconsistent elsewhere. Study: no Bayer-specific fields exist.
