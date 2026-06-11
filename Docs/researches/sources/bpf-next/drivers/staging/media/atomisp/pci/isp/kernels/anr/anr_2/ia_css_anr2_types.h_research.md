# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_types.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_types.h`
Public ANR v2 threshold type. Defines `ANR_PARAM_SIZE 13` and `struct ia_css_anr_thres { s16 data[13 * 64]; }`. This is the public flat representation later reshaped for VMEM. Risk is baked-in table size assumptions across host and firmware.
