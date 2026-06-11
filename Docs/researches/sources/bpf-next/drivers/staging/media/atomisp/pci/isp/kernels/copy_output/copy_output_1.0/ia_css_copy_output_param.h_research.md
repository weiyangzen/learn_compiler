# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output_param.h`
Purpose: defines both public and ISP config structs for copy-output. Important symbols: `ia_css_copy_output_configuration`, `sh_css_isp_copy_output_isp_config`. Dependencies: none explicitly included, so expected integer/bool typedef visibility comes from includers. Integration/risk: lack of direct includes makes this header fragile if included standalone. Study: only field is `enable`, widened from `bool` to `u32` for ISP storage.
