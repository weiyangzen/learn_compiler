# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw.host.c`
Purpose: configures raw-input DMA and stream-format metadata for the ISP raw stage, including ISP2401-specific crop/padding handling. Important symbols: `css2isp_stream_format`, `ia_css_raw_config`, `ia_css_raw_configure`. Dependencies: frame/binary APIs, `isp_types.h`, pipeline info, DMA config, `IS_ISP2401`. Integration/risk: raw-packed formats bypass the usual divisibility assert; stream-format mapping defaults unrecognized formats to raw; input frame selection changes on ISP2401. Study: this file is the key host bridge from AtomISP input-format enums to ISP stream-format enums and raw port metadata.
