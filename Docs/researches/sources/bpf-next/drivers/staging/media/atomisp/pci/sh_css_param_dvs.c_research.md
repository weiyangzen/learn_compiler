# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_dvs.c

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_dvs.c`
Builds and manages 6-axis DVS coordinate tables plus DVS statistics dispatch: `generate_dvs_6axis_table()` creates default Y/UV coordinate grids from frame size and envelope offset, `generate_dvs_6axis_table_from_config()` clones an existing config, and `ia_css_dvs_statistics_get()` routes DVS1 vs DVS2 decoding. Integration is the host-side producer of GDC/DVS warp inputs; main risks are many heap allocations per table, implicit YUV420 geometry assumptions, and dimension-sensitive copy paths.
