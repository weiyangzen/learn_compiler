# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw_param.h`
Purpose: ISP config struct for raw input. Important symbols: `struct sh_css_isp_raw_isp_config` with DMA config, port settings, required BDS factor, stream format, crop offsets, and left-padding flag. Dependencies: `dma.h`, `type_support.h`. Integration/risk: several fields are only relevant on specific hardware generations. Study: host config fills almost every field in `ia_css_raw.host.c`, so this struct captures most ingress wiring semantics.
