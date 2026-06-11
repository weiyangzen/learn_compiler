# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr.host.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr.host.c`
ANR v1 host implementation. Provides a rich `default_anr_config` but `ia_css_anr_encode()` currently writes only `threshold` into `sh_css_isp_anr_params`, so most table fields are host-only or unused by this kernel revision. Also includes dump/debug helpers. Main risk is assuming `thresholds[]`/`factors[]` affect ISP behavior when visible encoding does not use them.
