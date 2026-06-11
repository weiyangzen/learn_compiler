# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output_types.h`
Purpose: public config types for output pin setup and flip flags. Important symbols: `ia_css_output_configuration`, `ia_css_output0_configuration`, `ia_css_output1_configuration`, `ia_css_output_config`. Dependencies: forward declaration of `struct ia_css_frame_info`. Integration/risk: separate output0/output1 structs are identical wrappers, likely for generated API differentiation. Study: only public scalar knobs are horizontal and vertical flip.
