# Research: sources/bpf-next/drivers/md/dm-vdo/packer.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/packer.h`
- Purpose: defines compressed-block format and packer public API/types.
- Important symbols/config:
  - `struct compressed_block_header`, `struct compressed_block`.
  - Limits: `DEFAULT_PACKER_BINS`, `VDO_COMPRESSED_BLOCK_DATA_SIZE`, `VDO_MAX_COMPRESSED_FRAGMENT_SIZE`.
  - Data structures: `struct packer_bin`, `struct packer`.
- Dependencies/integration:
  - Pulls in admin-state, encodings, statistics, wait-queue, and core constants/types.
- Risks:
  - Structures are `__packed`; serialized layout must remain stable for on-disk interpretation.
- Study notes:
  - `canceled_bin` is a first-class part of the design, not an error side list.
