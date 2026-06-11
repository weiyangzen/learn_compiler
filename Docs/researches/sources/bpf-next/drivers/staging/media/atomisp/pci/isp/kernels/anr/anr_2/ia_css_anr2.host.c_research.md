# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2.host.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2.host.c`
ANR v2 host encoder for threshold tables. `ia_css_anr2_vmem_encode()` copies flat `ia_css_anr_thres.data[]` into a 2D VMEM vectorized layout using `ANR_PARAM_SIZE` and `ISP_VEC_NELEMS`; debug trace is a stub. Integration is via generated `ia_css_process_anr2()` into `IA_CSS_ISP_VMEM`. Risk is hard dependence on vector dimensions matching the VMEM macro layout.
