# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared_check.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared_check.h`
- Purpose: compile-time offset/size validation for the shared FWIF base structs.
- Important symbols: assertions for DMA/UFO/cleanup structs, `rogue_fwif_cccb_ctl`, context-switch register snapshots, static render/compute context state, and the shared geometry/fragment command prefix.
- Dependencies/integration: included from `pvr_rogue_fwif_shared.h`; uses `linux/build_bug.h`.
- Risks/study notes: this header confirms that even the smallest shared structures are ABI-fixed. It is the quickest way to see which shared prefixes the rest of the stack relies on byte-for-byte.
