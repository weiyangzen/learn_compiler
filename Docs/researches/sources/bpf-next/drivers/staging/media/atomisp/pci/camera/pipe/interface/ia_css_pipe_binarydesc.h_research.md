# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_binarydesc.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/interface/ia_css_pipe_binarydesc.h`
**Purpose:** declares constructors for binary descriptors used to select ISP binaries for different pipeline stages. **Key symbols:** `ia_css_pipe_get_*_binarydesc()` family and `binarydesc_calculate_bds_factor()`. **Deps/integration:** depends on `ia_css_pipe`, frame info, binary descriptor, and rational BDS types; this is the planning API between high-level pipe config and binary selection. **Risks/study notes:** callers must supply partially mutable `frame_info` objects that functions both read and rewrite, so call ordering and buffer ownership matter.
