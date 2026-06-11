# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_util.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_util.h`
**Purpose:** small utility API for pipe/frame helper logic. **Key symbols:** input-format BPP lookup and output-frame array init/set helpers. **Deps/integration:** used by binary-descriptor builders and likely pipeline assembly code. **Risks/study notes:** thin wrappers, but the BPP helper is on the critical path for RAW frame descriptors.
