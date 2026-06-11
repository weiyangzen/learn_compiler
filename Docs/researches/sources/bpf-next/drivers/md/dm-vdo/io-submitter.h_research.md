# Research: sources/bpf-next/drivers/md/dm-vdo/io-submitter.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/io-submitter.h`
- Purpose: public interface for bio-submission infrastructure.
- Important symbols/config:
  - Exported constructors/destructors and submission entry points.
  - Inline wrappers: `vdo_submit_metadata_vio`, `vdo_submit_metadata_vio_with_size`, `vdo_submit_flush_vio`.
- Dependencies/integration:
  - Requires `constants.h` and `types.h` for VDO block sizing and core types.
- Risks:
  - Flush wrapper uses `REQ_OP_WRITE | REQ_PREFLUSH` and leaves a FIXME questioning whether pure `REQ_OP_FLUSH` is preferable.
- Study notes:
  - Metadata submission wrappers derive size from `vio->block_count * VDO_BLOCK_SIZE` unless caller overrides.
