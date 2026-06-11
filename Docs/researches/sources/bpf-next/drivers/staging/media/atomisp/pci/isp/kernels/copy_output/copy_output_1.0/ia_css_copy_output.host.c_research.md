# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output.host.c`
Purpose: host-side configuration helper for a boolean “copy output” feature. Important symbols: `default_config`, `ia_css_copy_output_config`, `ia_css_copy_output_configure`. Dependencies: `ia_css_binary.h`, `ia_css_isp_configs.h`, `isp.h`, configuration function `ia_css_configure_copy_output`. Integration/risk: config struct is tiny and copied directly; the feature is globally enabled per binary, so misuse is at pipeline setup time rather than per-frame. Study: this is typical of host wrappers around `ia_css_configure_*` infrastructure.
