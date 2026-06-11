# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_tables.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_tables.h`
**Purpose:** header-only preset tables for image effects and tuning blocks. **Key symbols:** static `ia_css_cc_config`, `ia_css_macc_table`, and `ia_css_ctc_table` instances such as `sepia_cc_config`, `blue_macc_table`, and `vivid_ctc_table`. **Deps/integration:** depends on `sh_css_params.h`; these tables are intended to be copied into ISP/CSS config paths when effect modes are selected. **Risks/study notes:** because the objects are `static` in a header, every including translation unit gets a private copy, which is safe but bloats code/data and can hide accidental divergence if one TU mutates a supposedly preset table.
