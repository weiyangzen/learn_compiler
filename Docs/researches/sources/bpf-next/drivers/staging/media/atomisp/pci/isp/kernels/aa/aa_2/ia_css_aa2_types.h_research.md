# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_types.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_types.h`
Public AA config type. `struct ia_css_aa_config` contains `u16 strength`, documented as `u0.13`, range `[0,8191]`, default `0`; it serves both YUV AA and Bayer AA. Integration point is `ia_css_isp_config` via `aa_config`/`baa_config`. Risk is mismatch between documentation and host default constants.
