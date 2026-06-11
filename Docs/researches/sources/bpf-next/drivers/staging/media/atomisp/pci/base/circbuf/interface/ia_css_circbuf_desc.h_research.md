# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/base/circbuf/interface/ia_css_circbuf_desc.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/base/circbuf/interface/ia_css_circbuf_desc.h`
**Purpose:** inline descriptor-only operations for circular buffers. **Key symbols:** `ia_css_circbuf_desc_is_empty/full/init/get_pos_at_offset/get_offset/get_num_elems/get_free_elems`. **Deps/integration:** depends on math/assert helpers and the descriptor layout from `ia_css_circbuf_comm.h`; allows descriptor math without full buffer object access. **Risks/study notes:** `ia_css_circbuf_desc_init()` only sets `size`, leaving `start/end/step` to be initialized elsewhere; `get_free_elems()` returns `size - used`, so the padding rule must be accounted for by the chosen `size`.
