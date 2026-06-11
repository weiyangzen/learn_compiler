# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_lrc_types.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lrc_types.h`
- Purpose: defines the persistent LRC object stored by submission code.
- Key symbols: `struct xe_lrc`, flags `XE_LRC_FLAG_INDIRECT_CTX` and `XE_LRC_FLAG_INDIRECT_RING_STATE`, embedded `xe_hw_fence_ctx`, and cached `ctx_timestamp`.
- Dependencies/configuration: couples BO ownership, ring state, descriptor encoding, and fence sequencing into one object.
- Integration role: internal storage backing the public API in `xe_lrc.h`.
- Risks/study notes: `ring.old_tail` is present in the type but not used in the visible code here, suggesting coordination with other submission paths outside this subset.
