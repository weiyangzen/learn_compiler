# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a.host.c`
Purpose: encodes AE/AWB/AF coefficients and decodes 3A statistics from HMEM, DMEM, and VMEM layouts. Important symbols: `default_3a_config`, `ia_css_s3a_configure`, `ia_css_s3a_encode`, `ia_css_s3a_hmem_decode`, `ia_css_s3a_dmem_decode`, `ia_css_s3a_vmem_decode`, `merge_hi_lo_14`. Dependencies: fixed-point helpers, BH histogram decode, grid metadata, debug support. Integration/risk: global `s3a_raw_bit_depth` is process-wide mutable state; histogram decode trusts counts enough to subtract out-of-area pixels from bin 0; VMEM decode depends on stride/chunk math tied to `deci_factor_log2` and `ISP_S3ATBL_HI_LO_STRIDE`. Study: this file is both a parameter encoder and a major host-side statistics unpacker.
