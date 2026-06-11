# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output.host.c`
Purpose: encodes output flip flags and configures DMA/metadata for up to two output pins. Important symbols: `default_output_config`, `ia_css_output_encode`, `ia_css_output_config`, `ia_css_output0/1_config`, `ia_css_output*_configure`, dump/debug. Dependencies: frame/binary APIs, `ia_css_isp_configs.h`, DMA config, `ia_css_frame_info_to_frame_sp_info`. Integration/risk: `enable` is inferred from `info != NULL`; divisibility assumptions on vector width apply; output0/1 are thin wrappers over the generic output config. Study: this stage bundles both image-orientation controls and per-output DMA geometry.
