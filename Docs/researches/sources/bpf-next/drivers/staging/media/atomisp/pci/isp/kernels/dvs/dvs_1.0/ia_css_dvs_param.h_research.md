# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs_param.h`
Purpose: DVS ISP config struct. Important symbols: `struct sh_css_isp_dvs_isp_config` with horizontal/vertical block counts. Dependencies: optional `dma.h`, `uds` param header. Integration/risk: sparse struct reflects that heavy warp data lives outside this config in separate host-data buffers. Study: the config only sizes the DVS stage; the morph table is handled by the host helpers in the `.c` file.
