# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_offset.h

Source group: `group-001484-36eef45ccb72`
Grouped report: `Docs/researches/groups/group-001484-36eef45ccb72_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_offset.h`
- Purpose: offset table for HDP 5.0.0, again under `hdp_hdpdec` at base `0x3c80`.
- Important symbols: keeps `mmHDP_*` naming; includes surface flags, `mmHDP_READ_CACHE_INVALIDATE`, `mmHDP_MEM_POWER_CTRL`, split IOV logs (`LOG` and `LOG2`), and the full XDP/P2P register block.
- Dependencies: operationally paired with `hdp_5_0_0_sh_mask.h`; structurally similar to 4.4.2 but with a different symbol prefix convention.
- Integration role: provides the address map for newer HDP programming while preserving enough naming continuity for existing `mmHDP_*`-style consumers.
- Risks: despite the familiar prefix, this is not the same layout as 4.0; some registers reappear (`READ_CACHE_INVALIDATE`) while others follow newer power/IOV structures, so version detection in callers matters.
- Study notes: this header looks like a hybrid evolution: newer surface/power/IOV facilities from 4.4.2 plus some older-style registers retained.
