# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.c`
BNLM host encoder, more algorithmic than most kernel glue. `bnlm_lut_encode()` validates/normalizes small threshold/value LUTs into vectorized VMEM blocks replicated across the ISP vector width; `ia_css_bnlm_vmem_encode()` builds all VMEM lookup structures plus helper arrays like `div_lut_intercepts` and `power_of_2`; `ia_css_bnlm_encode()` fills DMEM scalars; debug tracing prints scalar knobs. Risks: assertion-only validation, implicit LUT size expectations (`2..16`), and baked approximation tables (`div_lut_*`) that are easy to break numerically.
