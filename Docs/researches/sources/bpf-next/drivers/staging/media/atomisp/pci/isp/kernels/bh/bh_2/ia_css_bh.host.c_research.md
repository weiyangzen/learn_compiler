# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh.host.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh.host.c`
Brightness histogram/3A support host code. `ia_css_bh_encode()` converts AE Y coefficients from public 3A config into fixed-point ISP params using `uDIGIT_FITTING`, while `ia_css_bh_hmem_decode()` deinterleaves hardware histogram memory into RGBy outputs. Generated param code also marks HMEM0 dirty when present. Risks: dependence on HMEM size/layout macros and fixed-point conversion correctness.
