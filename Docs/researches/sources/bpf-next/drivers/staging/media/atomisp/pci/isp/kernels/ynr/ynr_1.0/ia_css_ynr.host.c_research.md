# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr.host.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr.host.c`
Implements older YNR/YEE encoding plus defaults and debug dumping. `ia_css_nr_encode()` maps Y-noise and chroma thresholds to ISP scales; `ia_css_yee_encode()` computes many edge-enhancement thresholds, gains, clips, and directional parameters from `ia_css_yee_config`; `ia_css_init_ynr_state()` just zeroes state memory. Dependencies include BNR host header for related config semantics, fixed-point helpers, and debug output. Risks: several constants are hard-coded magic values, `size` is ignored, and `ia_css_yee_dump()` does not null-check its input unlike `ia_css_nr_dump()`.
