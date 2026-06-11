# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/util/interface/ia_css_util.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/util/interface/ia_css_util.h`
**Purpose:** declarations for shared camera/CSS validation and format utility routines. **Key symbols:** errno conversion, VF/input/resolution checks, resolution comparison helpers, BPP mapping, and raw/YUV classification. **Deps/integration:** cross-cutting helper layer for binary selection and stream validation. **Risks/study notes:** semantics of “zero resolution” are encoded as either dimension being zero, which is stricter than the name alone suggests.
