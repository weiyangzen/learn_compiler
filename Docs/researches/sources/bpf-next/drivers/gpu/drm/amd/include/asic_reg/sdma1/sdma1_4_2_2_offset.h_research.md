# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_offset.h

Source group: `group-001532-3ab43fbb3f1c`
Grouped report: `Docs/researches/groups/group-001532-3ab43fbb3f1c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_offset.h`
- Purpose: defines the MMIO offset map for a newer SDMA1 revision, v4.2.2, relative to base address `0x6180`.
- Important symbols/configuration: the common/global block is mostly similar to v4.0, but the visible map adds `mmSDMA1_GPU_IOV_VIOLATION_LOG2` and expands queue families beyond `RLC1` to `RLC2` through `RLC7`. Queue regions are also renumbered compared with v4.0.
- Key visible differences from `sdma1_4_0_offset.h`: different base address, shifted `PAGE`/`RLC*` offsets, extra IOV logging register, and many more RLC queue instances. That indicates a materially different hardware register layout, not a cosmetic rename.
- Dependencies/integration role: this header would be the correct address map for software targeting SDMA1 v4.2.2 hardware. In this prompt subset it stands alone as an offset file; matching defaults/field masks for the new registers are not shown.
- Risks: this file is not interchangeable with the v4.0 offset header. Reusing old queue offsets or assuming only `RLC0/RLC1` exist would miss registers or hit the wrong ones.
- Study notes: the expansion from `RLC0-1` to `RLC0-7` is the main architectural signal in this file. When studying version-specific driver logic, this is the strongest clue that queue/context scaling changed across revisions.
