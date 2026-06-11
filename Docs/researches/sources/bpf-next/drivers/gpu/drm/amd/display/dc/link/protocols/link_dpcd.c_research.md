# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.c`
- Purpose: low-level DPCD read/write wrapper with partition-aware transaction splitting and mandatory-block read extension.
- Key symbols/config: `core_link_read_dpcd()`, `core_link_write_dpcd()`, `mandatory_dpcd_partitions[]`, `mandatory_dpcd_blocks[]`, `dpcd_get_next_partition_size()`, `dpcd_extend_address_range()`, `dpcd_reduce_address_range()`.
- Dependencies: transport is delegated to `dm_helpers_dp_read_dpcd()` / `dm_helpers_dp_write_dpcd()`. Address constants come from DRM DP headers and local `dpcd_defs.h`.
- Integration/risk/study notes: this file is foundational for all higher-level link code. The partition table is security/ABI-sensitive because it decides which addresses can share one AUX transaction; the comments explicitly require total coverage and no overlaps. The block-extension logic allocates temporary buffers with `kcalloc`, so caller-visible reads may involve hidden range growth.
