# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2_types.h`
Public config types for still-path YNR2 and FC2, with documented fixed-point ranges and defaults. This is the higher-level tuning ABI consumed by the host encoders. Study note: FC uses asymmetric positive/negative edge limits, which explains the mixed unsigned/signed fields in the param header.
