# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_1_offset.h

Source group: `group-001528-545f8b204993`
Grouped report: `Docs/researches/groups/group-001528-545f8b204993_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_1_offset.h`
Purpose: MMIO offset map for SDMA0 4.1. Like the 4.0 offset file, it provides symbolic register addresses and `*_BASE_IDX` metadata.

Important symbols/configuration: block base remains `0x4980`, and low-level/global register ordering is broadly similar. The major visible layout change versus 4.0 is structural removal of `mmSDMA0_VF_ENABLE`, `mmSDMA0_PHASE2_QUANTUM`, and the entire `PAGE_*` queue region; after `GFX_*`, offsets jump directly to `RLC0_*` at `0x0140`. `RLC0_*` and `RLC1_*` still mirror each other.

Dependencies: paired with the 4.1 default header and whatever 4.1 field-mask header exists elsewhere. As with the 4.0 map, these symbols are only useful when combined with MMIO access code.

Integration role: defines the hardware-facing register ABI for SDMA0 4.1. Any per-ASIC dispatch layer in the driver must select this header instead of the 4.0 one to avoid touching nonexistent or repurposed registers.

Risks: the missing `PAGE_*` block is a concrete source of porting bugs from 4.0. Similar names and mostly similar offsets can lull code into assuming the maps are interchangeable when they are not. Since `BASE_IDX` is uniformly `0`, multi-window behavior is not described here.

Study notes: use this file to understand the 4.1 register surface area reduction. The direct comparison with 4.0 is the quickest way to locate revision-sensitive code paths.
