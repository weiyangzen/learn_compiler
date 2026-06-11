# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_hw.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_hw.h`
- Purpose: shared hardware register map, bit helpers, descriptor formats, and exported low-level interfaces for the original X-Gene driver.
- Important symbols/config: ring manager registers, MAC/stat indirect access offsets, descriptor layouts (`xgene_enet_raw_desc`, `xgene_enet_raw_desc16`), error enums, ring-owner helpers, and ops externs.
- Dependencies/integration: included by nearly all original-xgene source files; provides the packed-field helper layer used to build descriptors and hardware state.
- Risks/study notes: this header defines the wire format for descriptors and ring configuration; bitfield correctness is essential for both DMA and statistics paths.
