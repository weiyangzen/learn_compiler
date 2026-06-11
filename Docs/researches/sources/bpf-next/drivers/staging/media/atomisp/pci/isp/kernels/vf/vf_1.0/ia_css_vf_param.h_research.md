# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf_param.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf_param.h`
Defines the ISP-side VF decimation payload: `sh_css_isp_vf_isp_config` contains downscale bits, enable flag, frame info, and DMA width/port config. `VFDEC_BITS_PER_PIXEL` aliases `GAMMA_OUTPUT_BITS`, linking VF output bit depth to gamma output format. Integration role is binary parameter marshaling; risk is tight coupling to vector width and DMA element sizing.
