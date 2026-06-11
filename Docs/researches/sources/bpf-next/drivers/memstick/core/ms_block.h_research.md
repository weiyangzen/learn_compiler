# Research: sources/bpf-next/drivers/memstick/core/ms_block.h

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/memstick/core/ms_block.h`
- Purpose: private header for the legacy block driver; defines on-media boot structures, driver constants, runtime state (`struct msb_data`), state-machine enums, and debug helpers.
- Key symbols/deps/integration: media geometry/FTL constants (`MS_BLOCKS_IN_ZONE`, `MS_BLOCK_INVALID`, boot IDs), packed wire-layout structs (`ms_boot_header`, `ms_boot_page`, `ms_cis_idi`), and the large per-device state object that ties block layer, cache, FTL, memstick registers, and protocol state together; depends on `linux/memstick.h` for register/bit definitions.
- Risks/study notes: all packed structs are ABI/on-media sensitive and paired with manual endian conversion in `.c`; `valid_cache_bitmap` is a single-word bitmap, so the implementation is not a generic arbitrary-page-count cache; this file is the quickest map of what persistent media metadata the driver trusts.
