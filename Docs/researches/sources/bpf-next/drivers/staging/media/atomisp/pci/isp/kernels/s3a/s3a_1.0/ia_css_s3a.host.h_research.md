# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a.host.h`
Purpose: declarations for S3A encode/configure and statistics decoders. Important symbols: `default_3a_config`, `ia_css_s3a_configure`, `ia_css_s3a_encode`, decode helpers. Dependencies: `ia_css_s3a_types.h`, `ia_css_s3a_param.h`, BH host header. Integration/risk: users must call `ia_css_s3a_configure(raw_bit_depth)` before encoding AWB thresholds correctly. Study: this header is the main entry point for 3A stats plumbing.
