# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_heap_config.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_heap_config.h`
- Purpose: defines the Rogue device virtual-address heap layout used in application memory contexts, with explicit reserved/free regions and named heap bases/sizes.
- Important symbols: heap constants such as `ROGUE_GENERAL_HEAP_BASE/SIZE`, `ROGUE_PDSCODEDATA_HEAP_*`, `ROGUE_RGNHDR_HEAP_*`, `ROGUE_USCCODE_HEAP_*`, `ROGUE_FW_HEAP_BASE`, `ROGUE_TRANSFER_FRAG_HEAP_*`, and `ROGUE_VISTEST_HEAP_*`.
- Dependencies/integration: depends only on `linux/sizes.h`; comments note that some heap bases are programmed into global GPU registers and therefore must stay globally consistent across client configurations.
- Risks/study notes: layout choices encode hardware/quirk constraints, especially the BRN63142 region-header placement near the top of a 16 GiB-aligned range. The comments are part of the spec; incorrect overlap or misalignment would be catastrophic for VM setup.
