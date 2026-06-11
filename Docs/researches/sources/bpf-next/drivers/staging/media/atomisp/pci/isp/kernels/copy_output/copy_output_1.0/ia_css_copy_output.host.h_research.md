# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output.host.h`
Purpose: declares configuration encode and binary-configuration helper for copy-output. Important symbols: `ia_css_copy_output_config`, `ia_css_copy_output_configure`. Dependencies: `type_support.h`, `ia_css_binary.h`, `ia_css_copy_output_param.h`. Integration/risk: exposes two layers, raw param fill and higher-level binary configuration. Study: note the ISP config struct lives in the param header, not a separate types file.
