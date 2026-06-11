# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_offset.h

Source group: `group-001532-3ab43fbb3f1c`
Grouped report: `Docs/researches/groups/group-001532-3ab43fbb3f1c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_offset.h`
- Purpose: defines the MMIO register offsets for the SDMA1 v4.0 block, relative to the stated base address `0x5180`. Each register also gets a `_BASE_IDX`, always `0` in this file.
- Important symbols/configuration: the file is organized into a common/global region (`0x0000`-`0x0061`) and repeated queue regions for `GFX` (`0x0080`+), `PAGE` (`0x00e0`+), `RLC0` (`0x0140`+), and `RLC1` (`0x01a0`+). The register names mirror the default and mask headers exactly.
- Dependencies: intended to be used with the matching `sdma1_4_0_sh_mask.h` for field packing/unpacking and `sdma1_4_0_default.h` for reset-state expectations. On its own it only locates registers.
- Integration role: this is the address map that low-level AMDGPU/DRM code would use to build read/write operations against SDMA1 v4.0 registers and queue state.
- Risks: offset maps are ABI-like for hardware access; mixing this header with another SDMA generation would corrupt accesses. The sparse numbering and gaps mean consumers must use named constants, not assumptions about contiguity.
- Study notes: the identical naming across queue families makes it easy to see the hardware model: one shared control block plus several per-context ring/IB engines.
