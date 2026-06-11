# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2.host.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2.host.c`
Host defaults and encoder for Bayer Noise Reduction 2.2. `default_bnr2_2_config` seeds many gain/threshold/detail parameters, and `ia_css_bnr2_2_encode()` performs a field-for-field copy into `sh_css_isp_bnr2_2_params`; debug tracing dumps every knob when enabled. This is a clean example of a public config matching ISP layout closely. Risk is mostly numerical tuning quality rather than marshaling complexity.
