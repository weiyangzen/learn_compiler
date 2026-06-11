# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_rss.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_rss.h`
- Purpose: RSS parameter container shared between NIC config and hardware programming.
- Important symbols/config: `struct aq_rss_parameters` with `base_cpu_number`, indirection table, and hash key storage sized by `AQ_CFG_RSS_*` constants.
- Dependencies/integration: initialized in `aq_nic_rss_init`, consumed by A0/B0 RSS programming ops.
- Risks/study notes: the hash key array is stored as `u32[]` but initialized from bytes in `aq_nic.c`, so endianness/swab handling is in hardware backends.
