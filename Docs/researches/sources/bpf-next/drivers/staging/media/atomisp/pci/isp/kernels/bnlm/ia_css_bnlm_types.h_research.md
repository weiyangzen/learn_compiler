# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_types.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_types.h`
Public BNLM configuration surface. `struct ia_css_bnlm_config` exposes radial dependency toggles, exponential approximation coefficients, detail thresholds, match-quality indices, and many 15-threshold/16-value LUT pairs for different sub-functions. Integration is purely through the BNLM encoders. Study note: this config is expressive but easy to misuse because constraints are mostly enforced by assertions, not types.
