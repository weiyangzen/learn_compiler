# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_metrics.c

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_metrics.c`
Optional diagnostics module for PC histograms and frame counts: `sh_css_metrics_start_binary()` allocates per-binary histograms, `sh_css_metrics_sample_pcs()` samples ISP sink/PC registers, and `sh_css_metrics_start_frame()` increments global frame metrics. Risks: SP sampling is compiled out via `if (sp_histogram && 0)`, histogram allocation failure paths are partial, and there is no explicit bounds guard on sampled PCs against histogram length.
