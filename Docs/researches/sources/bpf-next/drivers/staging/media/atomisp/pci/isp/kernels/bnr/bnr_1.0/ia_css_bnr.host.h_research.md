# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr_1.0/ia_css_bnr.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr_1.0/ia_css_bnr.host.h`
Purpose: declares host encode/dump interface for legacy BNR. Important symbols: `ia_css_bnr_encode`, `ia_css_bnr_dump`. Dependencies: `sh_css_params.h`, `ynr/ynr_1.0/ia_css_ynr_types.h` for `ia_css_nr_config`, and `ia_css_bnr_param.h`. Integration/risk: unusual dependency on YNR types shows parameter reuse across kernels; the closing comment says `DP_HOST_H`, likely a harmless copy-paste typo. Study: follow the `ia_css_nr_config` source when tracing caller-visible tuning.
