# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_dvs.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_dvs.h`
DVS/SKC-DVS statistics ABI and helper API. Important items are `struct ia_css_isp_dvs_statistics`, `struct ia_css_isp_dvs_statistics_map`, the host/ISP unions, size `static_assert`, and allocate/translate/get/free entry points for DVS, DVS2, and SKC variants. Risks mirror 3A: callers should not directly consume raw ISP memory without translation/mapping discipline, and the correct union arm must match the selected statistics type.
