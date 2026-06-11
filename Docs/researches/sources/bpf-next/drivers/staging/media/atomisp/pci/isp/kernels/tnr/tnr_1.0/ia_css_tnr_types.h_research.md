# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_types.h`
Public TNR tuning contract: `ia_css_tnr_config` exposes `gain`, `threshold_y`, and `threshold_uv` with fixed-point semantics and extensive comments about motion gating and disable behavior. It is the human-facing configuration layer that `encode` functions later quantize into ISP registers. Main risk is semantic mismatch: comments define “0 disables” and `65535` as nearly-bypass for gain, so caller-side tooling must respect fixed-point ranges.
