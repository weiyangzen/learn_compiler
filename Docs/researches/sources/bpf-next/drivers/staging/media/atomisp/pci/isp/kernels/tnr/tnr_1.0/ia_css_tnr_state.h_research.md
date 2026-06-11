# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_state.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_state.h`
Minimal DMEM state definition for TNR double-buffering/history management: `tnr_in_buf_idx` and `tnr_out_buf_idx`. It depends only on base integer types, which makes it part of the low-level host/SP/ISP ABI. Study note: this is tiny but state-sensitive; correctness depends on external code updating indices consistently across frames.
