# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_types.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_types.h`
Public ANR v1 config/type header. Defines `ANR_BPP`, `ANR_ELEMENT_BITS` using `round_up()`, and `struct ia_css_anr_config` with `threshold`, a `4*4*4` threshold table, and three factors. Integration is through `ia_css_isp_config.anr_config`. Risk is dead fields or future-use fields with no visible encode path in this subset.
