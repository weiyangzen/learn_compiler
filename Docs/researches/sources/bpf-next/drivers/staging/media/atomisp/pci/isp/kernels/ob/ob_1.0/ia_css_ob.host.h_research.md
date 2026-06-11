# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob.host.h`
Purpose: declarations for OB1 stream config, encode, VMEM encode, dump/debug. Important symbols: `default_ob_config`, `ia_css_ob_configure`, `ia_css_ob_encode`, `ia_css_ob_vmem_encode`. Dependencies: `ia_css_ob_types.h`, `ia_css_ob_param.h`. Integration/risk: encode depends on separate stream config populated with raw bit depth and pipe version. Study: unlike many kernels, OB1 requires a preparatory `configure` step before encode.
