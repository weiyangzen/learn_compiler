# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_2_1_offset.h

Source group: `group-001484-36eef45ccb72`
Grouped report: `Docs/researches/groups/group-001484-36eef45ccb72_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_2_1_offset.h`
- Purpose: offset table for HDP 5.2.1 at base `0x3c80`, using `regHDP_*` naming.
- Important symbols: surface flags, `regHDP_DEBUG0`, `regHDP_MEM_POWER_CTRL`, split `GPU_IOV_VIOLATION_LOG`/`LOG2`, XDP/P2P mailbox and BAR registers, and `regHDP_XDP_MMHUB_ERROR`. Compared with 5.0.0, visible offsets omit `READ_CACHE_INVALIDATE` and `EDC_CNT`.
- Dependencies: the prompt does not include the matching 5.2.1 mask header, so only address-level research is possible here.
- Integration role: another ASIC-specific address catalog for HDP register access, likely selected by generation-specific driver tables.
- Risks: absence of some registers present in nearby versions is itself important; consumers cannot assume contiguous feature support across 5.x. Prefix differences (`regHDP_*` vs `mmHDP_*`) also complicate macro-sharing.
- Study notes: relative to 5.0.0, 5.2.1 appears closer to the 4.4.2 naming style and trimmed register surface, but conclusions about field semantics should wait for the missing companion mask header.
