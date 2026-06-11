# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2.host.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2.host.c`
Implements newer still-pipeline YNR2/YEE2 and fringe-control encoding mostly as direct struct copies. It provides default bypass-like configs, two encode functions, and debug printers; `ia_css_ynr_dump()` / `ia_css_fc_dump()` are only forward declarations here, so implementations are elsewhere or absent from this subset. Risks: defaults rely on raw `ISP_VEC_ELEMBITS`, and the missing dump bodies reduce traceability in this partial view.
