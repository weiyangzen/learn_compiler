# Research: sources/bpf-next/drivers/md/persistent-data/dm-space-map-metadata.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-metadata.h`
- Purpose: API and limits for the metadata space-map variant.
- Important symbols/configuration: `DM_SM_METADATA_BLOCK_SIZE`, `DM_SM_METADATA_MAX_BLOCKS`, `DM_SM_METADATA_MAX_SECTORS`, and constructors `dm_sm_metadata_init/create/open`.
- Dependencies: transaction manager and `dm_block_t`.
- Integration role: defines the self-managed metadata allocator’s public lifecycle.
- Risks: metadata device size is explicitly capped by the fixed inline index design; callers must honor these limits or creation clamps them.
- Study notes: the max-block formula matches the inline-index layout described in `dm-space-map-common.h`.
