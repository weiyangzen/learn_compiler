# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_stagedesc.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_stagedesc.h`
**Purpose:** declares helpers that convert binaries/firmwares/SP functions into pipeline stage descriptors. **Key symbols:** `ia_css_pipe_get_generic_stage_desc`, `ia_css_pipe_get_firmwares_stage_desc`, `ia_css_pipe_get_sp_func_stage_desc`. **Deps/integration:** bridges `ia_css_binary`, `ia_css_fw_info`, frames, and pipeline stage metadata. **Risks/study notes:** minimal API; semantic correctness depends on matching the right descriptor helper to the right stage type.
