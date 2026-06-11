# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr_types.h`
Public config types for BNR/YNR/CNR (`ia_css_nr_config`), edge enhancement (`ia_css_ee_config`), and combined `ia_css_yee_config`. Comments document cross-kernel reuse of `direction` and chroma thresholds. Integration role is caller-facing tuning; study note: `default_nr_config` values in the implementation do not match all comment defaults exactly, so verify intended tuning baseline from code, not comments alone.
