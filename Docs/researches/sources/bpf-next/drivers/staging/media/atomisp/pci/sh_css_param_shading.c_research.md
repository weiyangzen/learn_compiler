# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_shading.c

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_param_shading.c`
Implements shading-table preparation: `crop_and_interpolate()` bilinearly resamples source shading grids while accounting for cropping/padding, `prepare_shading_table()` adapts a sensor/full-res table to a binary’s SC grid/BDS/binning, and alloc/free helpers manage table memory. Integration is the SC parameter conversion path before DDR upload; risk is high arithmetic subtlety because the code mixes signed padding/cropping math, legacy vs non-legacy modes, and sensor/binning/BDS scaling in one flow.
