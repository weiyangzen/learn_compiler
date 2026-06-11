# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_table.host.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_table.host.c`
Default data table for ANR v2 thresholds. `default_anr_thres` is a large static initializer under `#if 1`, with a zeroed alternative disabled by preprocessor. Its only role is to seed host configs. Study note: because the table is opaque and large, verification usually means tracing where it is installed, not reading values manually.
