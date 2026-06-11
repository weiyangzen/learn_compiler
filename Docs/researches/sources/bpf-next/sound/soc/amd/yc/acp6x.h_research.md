# Research: sources/bpf-next/sound/soc/amd/yc/acp6x.h

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/amd/yc/acp6x.h`
Purpose: shared ACP6x constants, masks, small structs, and MMIO helpers. Important symbols are the ACP/WOV bit definitions, `pdm_dev_data`, `pdm_stream_instance`, `union acp_pdm_dma_count`, and the unusual `acp6x_readl/writel()` wrappers that expect callers to pass `mapped_base + absolute_register_address` and then subtract `ACP6x_PHY_BASE_ADDRESS`; this header binds all Yellow Carp sources together. Main risk: those helpers only work with absolute-offset macros, so mixing in relative offsets would produce bad MMIO accesses.
